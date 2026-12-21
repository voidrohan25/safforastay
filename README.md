# SafforaStay — Private Pool Villas in Lonavala & Khandala

**SafforaStay** is a 5-page hospitality website for booking curated private pool villas in Lonavala & Khandala.

---

## Project Structure (5 Pages + Shared Base)

```text
safforastay/
├── css/style.css        # Shared design system & responsive styles
├── js/data.js           # Shared site config, SVG icons, villa & gallery data
├── js/main.js           # Shared UI logic (navbar, filters, modals, forms)
├── images/              # Shared villa & gallery images
├── favicon.svg          # Site icon
├── index.html           # Page 1: Home (Member 1)
├── villas.html          # Page 2: Our Villas & Villa Details (Member 2)
├── about.html           # Page 3: About & Amenities (Member 3)
├── gallery.html         # Page 4: Property Gallery & Lightbox (Member 4)
└── contact.html         # Page 5: Contact, Reservations, FAQ & Terms (Member 5)
```

---

## 5-Member GitHub Collaboration Workflow

To demonstrate equal contribution across 5 team members using GitHub branches and Pull Requests:

| Member | Assigned Page | Branch Name |
| :--- | :--- | :--- |
| **Member 1** | `index.html` (Home) | `feature/home-page` |
| **Member 2** | `villas.html` (Our Villas & Details) | `feature/villas-page` |
| **Member 3** | `about.html` (About & Amenities) | `feature/about-amenities-page` |
| **Member 4** | `gallery.html` (Property Gallery) | `feature/gallery-page` |
| **Member 5** | `contact.html` (Contact, FAQ & Terms) | `feature/contact-faq-page` |

### Step 1: Initialize `main` Branch (Team Lead)
Push the shared base (`css/`, `js/`, `images/`, `favicon.svg`, `README.md`) to `main` first:
```bash
git init
git branch -M main
git add css/ js/ images/ favicon.svg README.md
git commit -m "chore: initialize SafforaStay base project with shared CSS, JS, and assets"
git remote add origin <YOUR_GITHUB_REPO_URL>
git push -u origin main
```

### Step 2: Each Member Creates Their Branch & Commits Their Page
Each member clones the repo, creates their branch from `main`, adds/edits their assigned HTML file, and pushes:

```bash
# Example for Member 1 (repeat with each member's branch & file):
git clone <YOUR_GITHUB_REPO_URL>
cd safforastay
git checkout -b feature/home-page

# Add/update your assigned page (e.g., index.html)
git add index.html
git commit -m "feat: build SafforaStay Home page (index.html)"
git push -u origin feature/home-page
```

- **Member 2**: `git checkout -b feature/villas-page` → `git add villas.html` → `git commit -m "feat: build Our Villas & Villa Details page (villas.html)"`
- **Member 3**: `git checkout -b feature/about-amenities-page` → `git add about.html` → `git commit -m "feat: build About & Amenities page (about.html)"`
- **Member 4**: `git checkout -b feature/gallery-page` → `git add gallery.html` → `git commit -m "feat: build Property Gallery page (gallery.html)"`
- **Member 5**: `git checkout -b feature/contact-faq-page` → `git add contact.html` → `git commit -m "feat: build Contact, FAQ & Terms page (contact.html)"`

### Step 3: Pull Requests & Merge to `main`
1. Each member opens a **Pull Request** on GitHub from their `feature/*` branch into `main`.
2. Review and merge all 5 Pull Requests into `main`.
3. GitHub **Insights → Contributors** and **Network Graph** will clearly show 5 separate feature branches and equal commits from all 5 members!
