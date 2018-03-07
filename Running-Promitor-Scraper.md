Running Promitor Scraper with the default metrics configuration is super easy:
```
docker run -d -p 8999:80 \
           -e "PROMITOR_CONFIGURATION_PATH=default-scrape-configuration.yaml" \
           tomkerkhove/promitor-scraper:alpha
```