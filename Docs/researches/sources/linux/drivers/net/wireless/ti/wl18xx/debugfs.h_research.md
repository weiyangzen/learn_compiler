# Research: sources/linux/drivers/net/wireless/ti/wl18xx/debugfs.h

## Purpose
Declares the wl18xx debugfs registration entry point.

## Important APIs and Data Structures
- Exposes `wl18xx_debugfs_add_files(struct wl1271 *wl, struct dentry *rootdir)`.

## Control Flow
No executable flow exists in the header. `main.c` installs this function in `wl18xx_ops.debugfs_init`, and wlcore calls it during debugfs setup.

## Dependencies
- Depends on wlcore declaring `struct wl1271` and Linux debugfs declaring `struct dentry` in including contexts.

## Integration Points
Connects wl18xx-specific debugfs implementation to the common wlcore debugfs initialization path.

## Risks
- Prototype drift would break the wlcore ops table assignment.
- Because the header does not include wlcore/debugfs headers itself, include ordering must provide type declarations.

## Test/Build Signals
- Compile coverage comes from `debugfs.c` and `main.c`.
- Runtime validation is visible wl18xx debugfs files under the wlcore debugfs root.
