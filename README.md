# 🎸 Mozart's Ghost — a beginner CTF

A tiny, beginner-friendly Capture The Flag challenge themed on the 1995 movie
**_The Net_**. In the film, Angela Bennett finds a hidden backdoor by clicking a
small **π** symbol in the corner of a cheesy band website. This recreates that
moment and turns it into a short, googleable puzzle chain.

**One flag. Three skills. ~10–15 minutes.** No tools to install — everything is
solvable with free websites you can find by searching.

### ▶️ Play it live

**https://twisted007.github.io/mozarts-ghost/**

## ▶️ How to play

1. Open the site (the live link, or `index.html` locally).
2. Explore the Mozart's Ghost band page… then find the way *in* that nobody
   notices. (Hint: look where the movie looked. Corners matter. So does
   **View Source**.)
3. Follow the trail. Each step hands you something to decode with a tool you can
   google for.
4. The final answer is a flag in the format `CTF{...}`.

Submit the flag however your club collects them (chat, form, honor system — your
call).

## 🧠 What it teaches

- Inspecting a page / reading HTML source for hidden links and comments
- Recognizing and decoding **Base64**
- Recognizing and solving a classic **Vigenère** cipher (with a hinted key)

## 🌐 Hosting it (GitHub Pages)

This is a static site — no build step.

1. Push this repo to GitHub.
2. Repo **Settings → Pages → Build and deployment → Deploy from a branch**.
3. Branch: `main`, folder: `/ (root)`. Save.
4. Your CTF goes live at `https://<your-username>.github.io/<repo-name>/`.

Share that URL with your club and you're done.

## 📁 Files

| File | Purpose |
|------|---------|
| `index.html`  | The Mozart's Ghost landing page (stage 1 lives here) |
| `style.css`   | 1995 band-site styling (red curtain, CRT, blink tags) |
| `backdoor.html` | The hidden page behind the π (stages 2–3) |

> Organizer note: the full walkthrough/answer key is in `SOLUTION.md`, which is
> **git-ignored** so it never gets pushed and never spoils the public repo.
