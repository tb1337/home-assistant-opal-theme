# Changelog

## 1.1.7 (2026-12-24)

- Checked against Home Assistant 2026.12.3: nothing changes in the look.
- Removed five variables Home Assistant no longer reads: `slider-color`,
  `sidebar-selected-text-color`, `input-ink-color`, `input-hover-line-color` and
  `input-disabled-fill-color`.

## 1.1.6 (2026-12-14)

- Checked against Home Assistant 2026.12: every variable Opal sets is still read, nothing
  changes in the theme. The new drag handle on a view tab while editing a dashboard takes
  the theme's colour, like the other edit controls.

## 1.1.5 (2026-11-27)

- Editing a dashboard: the header is tinted with the theme's colour and its title, buttons
  and view icons stay readable; the edit controls take the theme's colour, and hidden views
  and subviews are clearly fainter than the visible ones.

## 1.1.4 (2026-11-27)

- Only lights glow: a tile glows in its light's colour while the light is on; other tiles,
  such as a heating thermostat or a media player, stay plain glass.

## 1.1.3 (2026-11-27)

- Opal needs only one font now, Inter: headings use it too, and the README's font guide is
  shorter. Space Grotesk can be removed.

## 1.1.2 (2026-11-27)

- Glass effects with card-mod: a frosted header and sidebar, a soft sheen on every card, a
  lift on hover, and lit tiles that glow in the colour of their light.
- New screenshots, taken in Home Assistant itself, and a refreshed README with a guide to
  the fonts.

## 1.1.1 (2026-11-25)

- Screenshots of all six themes, light and dark, on a desktop and a phone, rendered from a
  demo dashboard by `script/screenshots.py`; its floor lamp shines violet to show that a
  colour light's tile glows in the light's colour.

## 1.1.0 (2026-11-25)

- Five gemstone variants next to Opal: Opal Emerald, Opal Amethyst, Opal Aquamarine, Opal
  Tourmaline and Opal Onyx, each with its own accent, a ground tinted to it and light spots
  in its tones. Opal itself is unchanged.
- `themes/opal.yaml` is now built from `src/` by `script/build.py`; the Validate workflow
  checks that it is up to date.
- Inactive states (off, clear, away) in slate instead of Home Assistant's neutral grey:
  their icons stand out from the light background, in the logbook too.
- Switches, buttons, checkboxes, radios, tabs, progress bars and pickers in Opal's
  periwinkle: they used Home Assistant's own cyan palette, which ignores `primary-color`.
- The code editor gets Opal's dark background again (the variable was renamed in Home
  Assistant).
- Removed 13 variables Home Assistant no longer reads; no visual change.

## 1.0.1 (2026-11-25)

- Changelog: 1.0.0 now reads as the first release it is. No change to the theme.

## 1.0.0 (2026-11-25)

First release.

- Frosted-glass cards, dialogs and bottom sheets, in a light and a dark mode.
- Soft coloured light (periwinkle, teal, pink) behind every page; the translucent sidebar
  lets it shine through.
- Readable form fields and opaque drop-down menus.
- With card-mod (optional): a glass header, a light sheen on cards, glowing active tiles and
  a blurred sidebar. The README lists what works with and without it.
- Listed in the Marketplace as "Opal Theme - Dark mode and light mode".
