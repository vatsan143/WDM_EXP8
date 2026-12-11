### EX8 Web Scraping On E-commerce platform using BeautifulSoup
### DATE:20-11-2026
### AIM: To perform Web Scraping on Amazon using (beautifulsoup) Python.
### Description: 
<div align = "justify">
Web scraping is the process of extracting data from various websites and parsing it. In other words, it’s a technique 
to extract unstructured data and store that data either in a local file or in a database. 
There are many ways to collect data that involve a huge amount of hard work and consume a lot of time. Web scraping can save programmers many hours. Beautiful Soup is a Python web scraping library that allows us to parse and scrape HTML and XML pages. 
One can search, navigate, and modify data using a parser. It’s versatile and saves a lot of time.
<p>The basic steps involved in web scraping are:
<p>1) Loading the document (HTML content)
<p>2) Parsing the document
<p>3) Extraction
<p>4) Transformation

### Procedure:

1) Import necessary libraries (requests, BeautifulSoup, re, matplotlib.pyplot).
2) Define convert_price_to_float(price) Function: to Remove non-numeric characters from a price string and convert it to a float.
3) Define get_amazon_products(search_query) Function: to Scrape Amazon for product information based on the search query.
4) Fetch and parse the HTML content then Extract product names and prices from the search results and Sort product information based on converted prices in ascending order.
5) Return sorted product data as a list of dictionaries.
6) Call get_amazon_products(search_query) to get product data based on the user's search query.
7) Check if products are found; if not, display "No products found."
8) Visualize Product Data using a Bar Chart

### Program:
```PYTHON
import requests
from bs4 import BeautifulSoup
import re
import matplotlib.pyplot as plt

def convert_price_to_float(price):
    # Remove currency symbols and commas, and then convert to float
    price = re.sub(r'[^\d.]', '', price)  # Remove non-digit characters except '.'
    return float(price) if price else 0.0

def get_amazon_products(search_query):
    base_url = 'https://www.amazon.in'
    headers = {
        'User-Agent': 'Your User Agent'  # Add your User Agent here
    }

    search_query = search_query.replace(' ', '+')
    url = f'{base_url}/s?k={search_query}'

    response = requests.get(url, headers=headers)
    products_data = []  # List to store product information

    if response.status_code == 200:
        /* TYPE YOUR CODE HERE

    return sorted(products_data, key=lambda x: convert_price_to_float(x['Price']))

search_query = input('Enter product to search on Amazon: ')
products = get_amazon_products(search_query)

# Displaying product data using a bar chart
if products:  # Check if products list is not empty
    product_names = [product['Product'][:30] if len(product['Product']) > 30 else product['Product'] for product in products]
    product_prices = [convert_price_to_float(product['Price']) for product in products]

    plt.figure(figsize=(10, 6))
    plt.barh(range(len(product_prices)), product_prices, color='skyblue')
    plt.xlabel('Price')
    plt.ylabel('Product')
    plt.title(f'Products and their Prices on Amazon for {search_query.capitalize()} (Ascending Order)')
    plt.yticks(range(len(product_prices)), product_names)  # Setting y-axis labels as shortened product names
    plt.tight_layout()
    plt.show()
else:
    print('No products found.')

```

### COMPLETE CODE:
```

import requests
from bs4 import BeautifulSoup
import matplotlib.pyplot as plt
import re
# Function to scrape products from Snapdeal
def get_snapdeal_products(search_query):
    url = f'https://www.snapdeal.com/search?keyword={search_query.replace(" ", "%20")}'
    headers = {
        'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) '
                      'AppleWebKit/537.36 (KHTML, like Gecko) '
                      'Chrome/117.0.0.0 Safari/537.36'
    }
    response = requests.get(url, headers=headers)
    products_data = []
    if response.status_code == 200:
        soup = BeautifulSoup(response.content, 'html.parser')
        products = soup.find_all('div', {'class': 'product-tuple-listing'})
        for product in products:
            title = product.find('p', {'class': 'product-title'})
            price = product.find('span', {'class': 'product-price'})
            rating = product.find('p', {'class': 'product-rating-count'})  # Assuming rating is shown with style attribute
            product_name = title.text.strip()
            product_rating = rating
            product_price=price.get_text()
            products_data.append({
                    'Product': product_name,
                    'Price': product_price,
                    'Rating': product_rating
                })

            print(f'Product: {product_name}')
            print(f'Price: ₹{product_price}')
            print(f'Rating Count: {product_rating}')
            print('---')
    else:
        print('Failed to retrieve content')
    return products_data


# Function to visualize the scraped data
def visualize_product_data(products):
    if products:
        product_names = [product['Product'][:25] + '...' if len(product['Product']) > 25 else product['Product']
                         for product in products]
        product_prices = [product['Price'] for product in products]

        # Creating the bar chart
        plt.figure(figsize=(12, 8))
        plt.barh(product_names, product_prices, color='skyblue')
        plt.xlabel('Price (INR)')
        plt.ylabel('Product')
        plt.title('Prices of Products on Snapdeal')
        plt.tight_layout()
        plt.show()
    else:
        print('No products to display.')



# Main function
if __name__ == "__main__":
    search_query = input('Enter product to search on Snapdeal: ')
    products = get_snapdeal_products(search_query)
    visualize_product_data(products)
```

### Output:

<img width="923" height="513" alt="image" src="https://github.com/user-attachments/assets/9f84d237-3f75-40ae-b0fa-5dfa9d588321" />

<img width="940" height="515" alt="image" src="https://github.com/user-attachments/assets/4a8bf849-cecf-4432-bfd9-5b4f41df8814" />

<img width="936" height="517" alt="image" src="https://github.com/user-attachments/assets/c12695a0-3209-4afa-9b39-d3adde5e229d" />

<img width="921" height="337" alt="image" src="https://github.com/user-attachments/assets/fa4cc4cc-1d3c-43c0-8146-9b2190316b0e" />

<img width="792" height="523" alt="image" src="https://github.com/user-attachments/assets/7236a033-955b-4d41-ae72-6eb0f5a6a7d8" />


### Result:

Thus, the Web Scraping on Amazon using (beautifulsoup) Python was performed successfully.
