# Velisse store preview

A static, single-page design preview of the Velisse women's footwear store.

## Files

- `index.html`: the whole site, including its HTML, CSS and JavaScript.
- `img/`: product photos, category photos and the five cut-out shoes for the hero (`float-*.webp`).
- `video/hero.mp4`: the looping clip in the offer banner.

## Run it

Keep the folder structure as it is and open `index.html` in a browser, or serve the folder with any static server, for example:

```
python3 -m http.server 8000
```

Pages are switched with the URL hash (`#shop`, `#cat-heels`, `#p-rosa`, `#checkout`, and so on). There is no backend: checkout, the newsletter and the contact form are preview-only. The bag and wishlist are saved in the browser's localStorage.

## Notes

- Fonts load from Google Fonts (Cormorant Garamond and Jost).
- Photos are free stock images from Unsplash, and the video is from Pexels. Replace them with your own product shots before going live.
- Ratings, the address and the phone number are sample data.
