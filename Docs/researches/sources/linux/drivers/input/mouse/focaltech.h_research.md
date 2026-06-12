# Research: sources/linux/drivers/input/mouse/focaltech.h

## Purpose

`focaltech.h` declares the FocalTech PS/2 touchpad detection and initialization contract used by the psmouse core.

## Important APIs/Data Structures

- `focaltech_detect(struct psmouse *psmouse, bool set_properties)` is always declared so the core can identify FocalTech devices by PNP ID.
- `focaltech_init(struct psmouse *psmouse)` is available only with `CONFIG_MOUSE_PS2_FOCALTECH`; otherwise an inline stub returns `-ENOSYS`.
- No public data structures are exposed; private state lives in `focaltech.c`.

## Control Flow

The header has no runtime flow. Its configuration guard lets `psmouse-base.c` compile detection-aware logic regardless of whether native protocol support is present, while preventing unresolved symbols for `focaltech_init()` when the driver is disabled.

## Dependencies

Consumers must provide `struct psmouse`, `bool`, and `-ENOSYS` definitions through kernel/psmouse headers. The header is intended for psmouse internals rather than standalone inclusion.

## Integration Points

`psmouse-base.c` uses `focaltech_detect()` in extension probing and `focaltech_init()` in the `PSMOUSE_FOCALTECH` protocol entry. `focaltech.c` provides the implementations under the same config guard.

## Risks

The main behavioral risk is configuration mismatch: detection remains important even when initialization is disabled because later PS/2 probes may disturb FocalTech hardware. Removing or hiding detection would change fallback safety. The `-ENOSYS` stub must remain compatible with psmouse init-failure handling.

## Test/Build Signals

Compile with and without `CONFIG_MOUSE_PS2_FOCALTECH` should both succeed. Runtime signal is indirect: configured builds should enter native FocalTech mode, while unconfigured builds should still detect and constrain probing before using compatibility mode.
