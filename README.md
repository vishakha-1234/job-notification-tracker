## Job Notification App – Design System Foundation

This repository contains the **foundational design system** for a premium B2C Job Notification App. It defines visual tokens, layout primitives, and core UI components, without adding any application features or business logic.

### Design Philosophy

- **Calm**: Low-contrast, intentional use of color, ample whitespace.
- **Intentional**: Fixed spacing scale; no ad-hoc sizes or one-off styles.
- **Coherent**: Shared tokens for color, typography, spacing, and radii.
- **Confident**: Large, serif headings paired with clean sans-serif body text.

### Core Foundations

- **Color system**
  - Background: `#F7F6F3` (off‑white, never pure white)
  - Primary text: `#111111`
  - Accent: `#8B0000` (deep red, primary action and emphasis)
  - Success: muted green (semantic)
  - Warning: muted amber (semantic)
  - **Rule**: Neutrals and semantic colors come from a fixed token set. No screen should use more than **four** semantic colors at once.

- **Typography**
  - Headings: serif stack (e.g. `Georgia, "Times New Roman", serif`)
  - Body: sans‑serif stack (e.g. `system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif`)
  - Base body size: **16–18px** with line-height **1.6–1.8**
  - Text blocks max-width: **720px**
  - No decorative fonts or arbitrary font sizes.

- **Spacing scale**
  - Allowed spacing values only: **8px, 16px, 24px, 40px, 64px**
  - All padding, margins, and gaps are multiples of this scale.

### Layout Shell

Every page follows the same global structure:

1. **Top Bar**
   - Left: App name (`Job Notification App`)
   - Center: Progress indicator (`Step X / Y`)
   - Right: Status badge (`Not Started` / `In Progress` / `Shipped`)
2. **Context Header**
   - Large serif headline
   - Single-line subtext defining the purpose of the current step
3. **Primary Workspace (70%) + Secondary Panel (30%)**
   - Primary: cards and core interaction surfaces
   - Secondary: step explanation, copyable prompt box, consistent buttons
4. **Proof Footer**
   - Checklist-style proof of work:
     - □ UI Built
     - □ Logic Working
     - □ Test Passed
     - □ Deployed

This shell is implemented via layout utility classes and can be reused across all routes/pages.

### Components

- **Buttons**
  - Primary button: solid deep red (`#8B0000`), white text, consistent padding and border-radius.
  - Secondary button: outlined version using the same border-radius and spacing.
  - Shared transition: `150–200ms` `ease-in-out` on background, border, and color. No bounces or complex animations.

- **Inputs**
  - Clean, 1px borders using neutral tokens.
  - Clear focus state using the accent color (no heavy glows).
  - Consistent height, padding, and border-radius.

- **Cards**
  - Subtle 1px border.
  - No drop shadows.
  - Shared radius and internal padding using the spacing scale.

- **Badges and Status**
  - Status badge variants (e.g. `Not Started`, `In Progress`, `Shipped`) share the same shape and typography, with color driven by semantic tokens.

- **States**
  - Error states: explain what went wrong and how to fix it; never blame the user.
  - Empty states: explain why the area is empty and what the next action should be.
  - No blank screens; every surface provides guidance.

### Interaction Rules

- Transitions: `150–200ms` with `ease-in-out`.
- No bounce, parallax, or decorative animation.
- Hover and focus rely on subtle changes in border, background, or text color using existing tokens only.

### Files

- `index.html` – Example page that applies the global layout shell and core components.
- `styles/design-system.css` – Design tokens, layout primitives, and component styles.

This foundation is intentionally minimal but production-minded. It is meant to be extended with actual product flows without revisiting basic visual decisions.

