# Research: sources/linux/drivers/net/wireless/ti/wlcore/sysfs.h

## Purpose

`sysfs.h` declares the wlcore sysfs lifecycle functions used by the core driver to create and remove device attributes.

## Important APIs and Data Structures

- `wlcore_sysfs_init(struct wl1271 *wl)` creates wlcore sysfs attributes.
- `wlcore_sysfs_free(struct wl1271 *wl)` removes wlcore sysfs attributes.
- The header relies on `struct wl1271` being visible or forward-declarable through including translation units.

## Control Flow

- This header has no executable control flow. It provides the compile-time contract implemented by `sysfs.c`.

## Dependencies

- Consumers need wlcore type definitions before or alongside this header.
- Implementations depend on Linux device/sysfs APIs, but those are intentionally hidden from this header.

## Integration Points

- `main.c` includes this header and calls init/free during hardware registration and teardown.
- `sysfs.c` provides the definitions.

## Risks

- Prototype changes require synchronized edits in `main.c` and `sysfs.c`.
- The header does not include `wlcore.h`; it assumes including files have already made `struct wl1271` known enough for prototypes.

## Test and Build Signals

- Successful compilation of `main.c` and `sysfs.c` validates the declarations.
- Runtime validation belongs to `sysfs.c`: sysfs files are created after registration and removed during free.
