# Research: sources/linux/drivers/usb/typec/altmodes/displayport.h

## Purpose
This header exposes the DisplayPort Alternate Mode probe/remove helpers for other alternate-mode drivers, notably NVIDIA, and provides no-op fallback stubs when DisplayPort altmode support is disabled.

## Important APIs/Data Structures
- `dp_altmode_probe(struct typec_altmode *alt)`: registers/initializes DisplayPort altmode handling for a Type-C altmode device.
- `dp_altmode_remove(struct typec_altmode *alt)`: tears down DisplayPort altmode state.
- When `CONFIG_TYPEC_DP_ALTMODE` is disabled, inline stubs return `-ENOTSUPP` and do nothing.

## Control Flow
The header chooses between external declarations and stub definitions at compile time using `IS_ENABLED(CONFIG_TYPEC_DP_ALTMODE)`. There is no runtime logic in the header itself.

## Dependencies
- Requires `struct typec_altmode` to be declared by including code.
- Uses `-ENOTSUPP` in the disabled stub path, so including code must have errno definitions available.
- Depends on `CONFIG_TYPEC_DP_ALTMODE` from `altmodes/Kconfig`.

## Integration Points
- `displayport.c` implements and exports the real functions.
- `nvidia.c` includes this header and delegates NVIDIA VirtualLink SVID handling to the DP implementation.

## Risks
- Stub functions are non-static inline-style definitions in a header; they are only safe because the disabled path is simple and included in limited contexts.
- If NVIDIA Kconfig dependency changed, the fallback behavior would decide whether probe fails gracefully or links against missing DP symbols.

## Test/Build Signals
- Build with DP enabled should link against `displayport.c` exports.
- Build with DP disabled should compile consumers that include the header and receive `-ENOTSUPP` from probe.
