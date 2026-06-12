# Research: sources/linux/drivers/gpu/drm/xe/xe_wa.h

## Purpose
`xe_wa.h` declares Xe hardware workaround initialization, processing, dumping, tile application APIs, and OOB workaround query macros.

## Important APIs/data structures
- Declares device/GT init, OOB process, GT/engine/LRC process, tile workaround apply, and dump functions.
- `XE_GT_WA(gt, id)` tests generated GT OOB workaround bits after asserting OOB initialization.
- `XE_DEVICE_WA(xe, id)` tests generated device OOB workaround bits after asserting OOB initialization.
- `XE_DEVICE_WA_DISABLE(xe, id)` clears a generated device OOB bit.

## Control flow
- Header macros perform assertions before reading or clearing active workaround bitmaps, making initialization ordering part of the API contract.
- No table processing is implemented here; implementation is in `xe_wa.c`.

## Dependencies
- Includes `xe_assert.h` and relies on generated workaround enum names from generated headers included by C files that use the macros.
- Forward declares DRM printer, GT, hardware engine, and tile types.

## Integration points
- Used by platform init, GT/engine init, debugfs or printer dump code, and scattered OOB workaround sites.
- VM code queries `XE_GT_WA()` for a scratch-page VM create workaround.

## Risks
- Query macros require `wa_active.oob_initialized`; calling too early triggers assertions.
- Macro token-pasting couples callers to generated enum naming.
- Clearing device WAs is powerful and should be constrained to explicit policy/test cases.

## Test/build signals
- Assertions provide runtime/debug signal for initialization-order mistakes.
- Build depends on matching generated workaround enum names when macros are used.
