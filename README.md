# Accident SOS Helper

## 1. Theme and problem
Theme: Emergency response and care for road accident victims.
Accident ke waqt bystander ko aksar samajh nahi aata ki kise call kare, jagah kaise bataye aur kya kare.

## 2. Solution overview
Ek mobile web page: 112/108 call, location wala SMS/WhatsApp, paas ke hospital aur English first-aid steps. Users: bystanders, riders, unke parivaar.

## 3. How it works
HTML + JavaScript. Browser Geolocation API se location, `sms:` aur WhatsApp links se message, Google Maps search se hospitals, Web Speech API se steps ki awaaz. Contact number sirf phone ke browser mein save hota hai.

## 4. Setup and run
`python -m http.server 8000` chalayein aur http://localhost:8000 kholein. Phone par location ke liye HTTPS hosting chahiye (jaise GitHub Pages).

## 5. Data or components
Koi dataset ya hardware nahi. Cost: free static hosting.

## 6. Results
Abhi test karna baaki hai. Yahan phone model, location accuracy aur SMS tak laga samay likhein.
Limitations: message user ko khud send karna padta hai; hospital search aur WhatsApp ko internet chahiye; awaaz phone ke English voice support par depend karti hai. First-aid text kisi doctor ya trained first-aider se check karwayein.

## 7. Demo and pitch links
Video: (link)  Deck: (link)

## 8. Team
Yashasvi Rajput: (role). Baaki members jodein.
