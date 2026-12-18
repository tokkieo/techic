# ♔ Hime Gyaru F2U Template — README ♡ ✧

> [!NOTE]
> **f2u** ٩(ˊᗜˋ*)و ✦  
> A glossy, blinged-out hime gyaru profile template with a loading screen, clickable status/DM/obsession toggle pills, four tabs (**Home**, **About Me**, **Gallery**, **Blog**), sparkles, and Web Audio sound effects!

---

## ✿ Quick How-To-Use Checklist („• ᴗ •„)♡

* **Step 1 — Grab the files:** Put `index.html` and your `image/` folder together in your project or GitHub repository.
* **Step 2 — Swap your images:** Replace the filenames inside `image/` (or update the `src="image/..."` paths in `index.html`) with your own pfp, gallery art, square deco pics, and blinkies.
* **Step 3 — Edit your text:** Open `index.html` and search for placeholder lines like `Your Title Here ♡`, `add pronouns • age • sign • mbti here`, and `#add like 1`.
* **Step 4 — Check on mobile & desktop:** Preview the page in your browser and test switching tabs, toggling the top pills, and toggling `♪ sfx: on/off`.

---

## ✦ What to Change & Where to Look

| Section / Feature | Where to Edit in `index.html` | Things to Watch Out For |
| :--- | :--- | :--- |
| **Header Banner & PFP** | `.leopard-banner`, `.main-title`, `.banner-sub`, `.banner-credit` | Keep the title and tagline short so they do not wrap awkwardly on small screens |
| **Toggle Pills** (`status`, `dms`, `obsession`) | `const pillOptions` inside `<script>` | Edit the text strings inside each array (`[ ... ]`) while keeping quotes and commas intact |
| **Home Tab** (Welcome + Mood Status + 4 Squares) | `#home` (`#home` split panels + `.mini-deco-row`) | Square images look cleanest when cropped close to a `1:1` ratio |
| **About Me Tab** (Profile Table + Bubbles + Links) | `#about` (`.stats-table`, `.bubble-pool`, `.socials-row`) | Update `href="#"` on `.social-btn` links so buttons go to your real profiles |
| **Gallery Tab** | `#gallery` (`.gallery-bento`) | The first item has class `wide` (`span 2`)—use a wider/banner-friendly image there |
| **Blog Tab** (Easter-Egg Feed) | `#blog` (`.blog-feed`) | Pre-filled with fun posts & comments by default; swap usernames/text or keep as an easter egg |
| **Blinkies & Sparkles / SFX** | `.bottom-deck`, `.bg-stars`, `playPop()` / `playChime()` | Some browsers only play sound effects after a click or tap (`♪ sfx: on`) |

---


## ♪ Template Layout Standard (For Future `zxo` Releases)

* **Consistent structure:** `README.md` with quick steps, a change/watch-out table, and clear F2U notes.
* **Interactive touches:** Toggleable status pills, tab switching, sparkle trail, and optional sound effects.
* **Easy customization:** Clear labels and short text blocks so anyone can set it up fast.
