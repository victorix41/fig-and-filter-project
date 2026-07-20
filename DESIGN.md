---
name: Artisanal Neighborhood
colors:
  surface: '#fff8f8'
  surface-dim: '#e1d8d9'
  surface-bright: '#fff8f8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#fbf1f2'
  surface-container: '#f5eced'
  surface-container-high: '#efe6e7'
  surface-container-highest: '#e9e0e1'
  on-surface: '#1e1b1c'
  on-surface-variant: '#4d444b'
  inverse-surface: '#342f30'
  inverse-on-surface: '#f8eeef'
  outline: '#7e747c'
  outline-variant: '#cfc3cc'
  surface-tint: '#755377'
  primary: '#331736'
  on-primary: '#ffffff'
  primary-container: '#4a2c4d'
  on-primary-container: '#ba94bb'
  inverse-primary: '#e3b9e3'
  secondary: '#7d5700'
  on-secondary: '#ffffff'
  secondary-container: '#ffc55f'
  on-secondary-container: '#755100'
  tertiary: '#22221e'
  on-tertiary: '#ffffff'
  tertiary-container: '#383733'
  on-tertiary-container: '#a2a09b'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffd6fe'
  primary-fixed-dim: '#e3b9e3'
  on-primary-fixed: '#2c1030'
  on-primary-fixed-variant: '#5b3c5e'
  secondary-fixed: '#ffdeaa'
  secondary-fixed-dim: '#f5bd58'
  on-secondary-fixed: '#271900'
  on-secondary-fixed-variant: '#5f4100'
  tertiary-fixed: '#e6e2dc'
  tertiary-fixed-dim: '#c9c6c0'
  on-tertiary-fixed: '#1c1c18'
  on-tertiary-fixed-variant: '#484743'
  background: '#fff8f8'
  on-background: '#1e1b1c'
  surface-variant: '#e9e0e1'
  surface-warm: '#FAF6F0'
  ink: '#221E1F'
  fig-deep: '#4A2C4D'
  amber-glow: '#D9A441'
typography:
  display-lg:
    fontFamily: Literata
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Literata
    fontSize: 36px
    fontWeight: '700'
    lineHeight: 44px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Literata
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 36px
  headline-sm:
    fontFamily: Literata
    fontSize: 22px
    fontWeight: '600'
    lineHeight: 28px
  body-lg:
    fontFamily: Hanken Grotesk
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Hanken Grotesk
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Hanken Grotesk
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.05em
  price-tag:
    fontFamily: Hanken Grotesk
    fontSize: 16px
    fontWeight: '700'
    lineHeight: 24px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 4px
  gutter: 24px
  margin-mobile: 20px
  margin-desktop: 64px
  container-max: 1100px
  section-gap: 80px
---

## Brand & Style
The design system reflects a "neighborhood cafe" vibe—warm, professional, and artisanal. It prioritizes the physical reality of the cafe (roasting, baking, pouring) over digital abstractions. The target audience includes local residents seeking a third space and professional office managers looking for reliable catering.

The chosen style is **Minimalism with Tactile influences**. It uses generous whitespace and high-quality typography to convey professionalism, while the warm color palette and organic shapes ensure the brand feels approachable and "hand-crafted." The interface should feel like a well-printed physical menu: legible, intentional, and grounded.

## Colors
The color palette is rooted in the physical ingredients of the cafe. **Deep Fig Purple** serves as the primary brand anchor, used for headers, primary buttons, and key brand moments. **Warm Amber** is strictly an accent color, reserved for highlights, active states, or subtle decorative elements—never for body text.

The background is a **Warm Off-White**, providing a softer, more paper-like feel than pure white, which reduces eye strain and enhances the "artisanal" aesthetic. All primary text is set in **Near-Black**, ensuring high legibility and a classic "ink on paper" feel.

## Typography
The typography pairing balances character with utility. **Literata** provides a "serif with character"—it is bookish and warm, echoing the literary and historical nature of an old picture-framing shop. It is used for all headings and editorial moments. 

**Hanken Grotesk** is used for body copy and UI elements. It is a clean, contemporary sans-serif that remains highly legible at small sizes, making it ideal for menu listings and catering details. 

- Use **display-lg** for the home page tagline and main headers.
- Use **label-md** with uppercase styling for secondary navigation and dietary markers.
- Menu prices should use **price-tag** styling to create a subtle visual distinction from the item names.

## Layout & Spacing
The layout follows a **fluid grid** model that transitions into a fixed-width container on larger screens. 

- **Mobile:** Single column only. All critical information (hours/address) must be visible above the fold. 
- **Desktop:** Maximum 12-column grid. Menus should cap at two columns to maintain legibility. Catering packages should be displayed in a 3-column side-by-side layout.
- **Rhythm:** A 4px baseline grid ensures vertical rhythm. Section gaps are generous (80px) to evoke a sense of calm and "stay as long as you like" hospitality.

## Elevation & Depth
In keeping with the artisanal theme, the design avoids heavy shadows or complex gradients. Instead, it uses **tonal layers** and **low-contrast outlines**.

- **Surfaces:** Most content sits directly on the primary background. 
- **Layers:** Use a slightly darker tint of the background (#F2EDE4) for card containers or catering package backgrounds to create subtle separation.
- **Outlines:** Use thin (1px) solid borders in the primary color at 10% opacity for menu section dividers.
- **Imagery:** Photographs should have soft edges or very subtle, diffused "ambient" shadows to feel like physical prints resting on a table.

## Shapes
The shape language is **Soft** (roundedness: 1). This choice avoids the clinical feel of sharp corners while steering clear of the overly bubbly "app" look of high roundedness.

- **Buttons & Inputs:** 0.25rem (4px) corner radius.
- **Cards & Photos:** 0.5rem (8px) corner radius.
- **Interactive Elements:** Navigation links and plain text links have no roundedness, relying on color or underlines for state changes.

## Components
- **Primary Button:** Solid fill of #4A2C4D (Deep Fig) with white text. Used only once per page for the main CTA.
- **Secondary Link:** Text-only with a 1px underline in #4A2C4D. Used for "Menu" links and general navigation.
- **Menu Items:** Listed with the item name in Hanken Grotesk Bold and the price in the same line, right-aligned or separated by a thin dotted leader line.
- **Dietary Chips:** Small, #D9A441 (Amber) outlined badges with 12px Hanken Grotesk Bold text.
- **Catering Cards:** Large-surface containers with #F2EDE4 background, featuring a Literata headline for the package name and a primary button at the bottom.
- **Opening Hours Table:** A simple, borderless table with columns for "Day" and "Hours." The current day can be highlighted with a subtle #D9A441 left-border accent.
- **Footer:** Set in a condensed version of the body style, using the #FAF6F0 background but with a thin horizontal rule separating it from the main content.