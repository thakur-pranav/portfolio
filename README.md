# Pranav Thakur: portfolio

A static site in plain HTML, CSS and JavaScript, animated with GSAP. There is no build step.

## Run it

```bash
python -m http.server 8000
```

Then open http://localhost:8000.

## Files

- `index.html`: the portfolio
- `resume.html`: the resume, with a print layout
- `images/`: project screenshots and artwork
- `assets/`: icons and the social preview image
- `vendor/`: third-party libraries, fonts and base styles

## Add a project

Copy one `<li>` inside `<ul data-flip="item">` in `index.html`, then change the image, text and links. Screenshots look best at a 2:1 ratio.
