# Master Design System - Smart Investment Gateway (SIG) [Light Gradient Edition]

This document is the Global Source of Truth (Master) for the Smart Investment Gateway redesign. It defines the design tokens, visual rules, and accessibility standards for all page components, utilizing a light-bright gradient design system.

---

## 1. Design Tokens

### Color Tokens (Palette - Default Light Gradient Theme)

The site defaults to a vibrant, prestigious **Light Gradient Theme** with colorful overlays.

| Role | Light Mode Hex | Dark Mode Hex | CSS Variable | Purpose |
|------|----------------|---------------|--------------|---------|
| **Primary** | `#0F172A` | `#F8FAFC` | `--color-primary` | Main text, active headings |
| **Secondary** | `#334155` | `#CBD5E1` | `--color-secondary` | Subheadings, supporting labels |
| **Accent/CTA** | `#0284C7` | `#38BDF8` | `--color-accent` | Highlights, links, buttons |
| **Gold Accent** | `#B45309` | `#F59E0B` | `--color-gold` | Premium brand indicators, metrics highlights |
| **Background** | `bg-gradient-to-br from-indigo-50/70 via-sky-50/70 to-amber-50/70` | `#030712` | `--color-background` | Page canvas backdrops |
| **Surface/Card**| `rgba(255, 255, 255, 0.7)` | `rgba(15,23,42,0.45)` | `--color-card` | Frosted glass panel backgrounds |
| **Border** | `rgba(255, 255, 255, 0.4)` | `rgba(255,255,255,0.08)` | `--color-border` | Translucent border lines |
| **Ring** | `#0284C7` | `#38BDF8` | `--color-ring` | Keyboard focus ring outlines |

---

## 2. Interactive & Layout Additions

- **Navbar Scroll Triggers:**
  - At scroll position Y <= 70px: Background is fully transparent (`bg-transparent`), border is hidden (`border-transparent`).
  - At scroll position Y > 70px: Background fades into frosted glass (`bg-white/80 backdrop-blur-md`), border appears (`border-slate-200/80`), and adds a soft shadow.
- **Client Logo Infinite Ticker:**
  - Scrolls horizontally continuously without user input using CSS keyframe scroll translate animations.
  - Pauses on hover/focus to prevent layout shifts and meet accessibility guidelines.
- **Image Integration Rules:**
  - All cards (services, news, workshops) must contain a top-anchored or side-anchored image with aspect ratio `16:9` or `video-cover` styling.
  - Image borders must follow container roundings (`rounded-t-2xl` or `rounded-l-2xl`).
- **Logo Presentation:**
  - Display the official logo file directly without background boxes, borders, or custom padding constraints.
  - Target height: `h-16` (64px) for premium branding visibility.
