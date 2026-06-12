# Research: sources/linux/drivers/hid/usbhid/hid-pidff.h

## Purpose
`hid-pidff.h` declares the USB HID PID force-feedback initialization API and the quirk bits used to adapt `hid-pidff.c` to non-compliant or incomplete HID PID descriptors. It is the narrow public contract for drivers that want to attach generic PID force-feedback support to a HID device.

## Important APIs/data structures
- `hid_pidff_init(struct hid_device *hid)` initializes PID force feedback with no initial quirks.
- `hid_pidff_init_with_quirks(struct hid_device *hid, u32 initial_quirks)` initializes PID force feedback while seeding a quirk mask.
- Quirk bits are `HID_PIDFF_QUIRK_MISSING_DELAY`, `HID_PIDFF_QUIRK_MISSING_PBO`, `HID_PIDFF_QUIRK_PERMISSIVE_CONTROL`, `HID_PIDFF_QUIRK_FIX_CONDITIONAL_DIRECTION`, `HID_PIDFF_QUIRK_PERIODIC_SINE_ONLY`, `HID_PIDFF_QUIRK_MISSING_NEG_COEFFICIENT`, `HID_PIDFF_QUIRK_MISSING_NEG_SATURATION`, and `HID_PIDFF_QUIRK_MISSING_DEADBAND`.
- When `CONFIG_HID_PID` is disabled, both init symbols are defined as `NULL` macros so callers can conditionally test or assign the function pointer without linking the implementation.

## Control flow
- The header has no runtime control flow. It selects declarations or `NULL` stubs at preprocessing time based on `IS_ENABLED(CONFIG_HID_PID)`.
- Callers pass a parsed `struct hid_device` to the init function; the implementation then performs report discovery and input FF callback registration.

## Dependencies
- Depends on Linux bit helpers through `BIT(n)` being visible from included kernel headers in callers, and on `struct hid_device` from HID headers.
- Its declarations match exported functions in `hid-pidff.c`.

## Integration points
- Included by `hid-pidff.c` and by HID drivers that need generic PID force-feedback support.
- Quirk constants are a shared vocabulary between device-specific matching logic and the generic PIDFF implementation.
- The `NULL` macro behavior lets optional support compile in code paths where force-feedback PID support is not configured.

## Risks
- The `NULL` macro fallback means callers must handle absent support before invoking the init symbol. Unconditional calls in builds without `CONFIG_HID_PID` would fail at compile time or through invalid call patterns depending on context.
- Quirk bits directly influence descriptor validation and report writes. Assigning a quirk to the wrong device can hide descriptor bugs or force degraded behavior.
- The header does not document which devices need which quirks; that knowledge lives in caller match tables and the implementation.

## Test/build signals
- Build signals are primarily configuration based: with `CONFIG_HID_PID=y/m`, external code should link against the exported functions; without it, callers should compile with `NULL` feature checks.
- Runtime testing is delegated to `hid-pidff.c`, but quirk-specific devices should verify that initialization succeeds and that the expected fields are skipped or corrected.
