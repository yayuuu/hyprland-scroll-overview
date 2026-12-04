Normally ScrollOverview draws each workspace card at the full monitor size, while Hyprland places windows inside the monitor's work area. If a bar, dock, or other layer-shell surface reserves space, that area shows up as an empty strip in the preview.

`ignore_reserved_area` defaults to `true`, so the overview maps the work area onto the whole monitor while it is open. Set it to `false` to keep the reserved strip visible in the overview:

```lua
hl.config({
    plugin = {
        scrolloverview = {
            ignore_reserved_area = false,
        },
    },
})
```

Or in Hyprlang:

```ini
plugin {
    scrolloverview {
        ignore_reserved_area = false
    }
}
```

Effects:

- The overview card still fills the entire monitor, and window previews and drop targets are stretched from the work area to fill it. There is no empty strip where the bar or dock normally sits.
- Your normal Hyprland layout is untouched: windows still respect reserved space when the overview is closed.
- The setting accepts the usual per-monitor overrides, so it can be enabled only on monitors with reserved space.

The stretch is proportional to the reserved area. For example, a monitor with a 26 px top bar maps a 1920x1054 work area onto a 1920x1080 card, a 2.5% vertical stretch.

Layer-shell surfaces drawn inside the card (background and bottom layers) keep their normal mapping; only window previews and hit testing use the full-monitor mapping.
