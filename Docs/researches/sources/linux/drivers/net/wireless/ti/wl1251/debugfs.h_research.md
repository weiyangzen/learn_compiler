# Research: sources/linux/drivers/net/wireless/ti/wl1251/debugfs.h

## Purpose
This header declares the WL1251 debugfs lifecycle API.

## Important APIs/Data Structures
- `wl1251_debugfs_init(struct wl1251 *wl)` allocates stats storage and creates debugfs entries.
- `wl1251_debugfs_exit(struct wl1251 *wl)` removes debugfs entries and frees stats storage.
- `wl1251_debugfs_reset(struct wl1251 *wl)` clears firmware/software debug counters.

## Control Flow
The core driver calls init during device setup, reset when counters need clearing or device state resets, and exit during teardown. Implementations live in `debugfs.c`.

## Dependencies
The header includes `wl1251.h` for the driver state type. It depends on debugfs support only through implementation code.

## Integration Points
- Used by the WL1251 core lifecycle to expose and clean up diagnostics.
- The implementation reads ACX statistics and driver TX queue state.

## Risks
- The API assumes a valid, initialized `struct wl1251` and does not encode partial-init state in the prototypes.
- Callers must pair init/exit to avoid leaked debugfs entries or stats memory.

## Test/Build Signals
- Compile checks validate prototypes against `debugfs.c`.
- Runtime signal is successful debugfs directory creation, readable counters, reset behavior, and clean removal on module unload.
