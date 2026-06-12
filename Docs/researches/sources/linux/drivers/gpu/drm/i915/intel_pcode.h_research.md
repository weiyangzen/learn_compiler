# Research: sources/linux/drivers/gpu/drm/i915/intel_pcode.h

## Purpose
This header declares the i915 PCODE mailbox API used by platform, power, and display code to communicate with Intel firmware.

## Important APIs/Data Structures
- `snb_pcode_read()` reads mailbox data and optional second data dword.
- `snb_pcode_write_timeout()` writes with a caller-provided timeout.
- `snb_pcode_write()` is the default one-millisecond write wrapper.
- `skl_pcode_request()` repeatedly sends a request until a masked reply matches.
- `intel_pcode_init()` waits for dGfx PCODE readiness.
- `snb_pcode_read_p()` and `snb_pcode_write_p()` format command and parameter fields for dGfx mailbox commands.
- `i915_display_pcode_interface` exports callbacks to display code.

## Control Flow
Callers choose direct read/write helpers for simple mailbox access, request/reply polling for firmware handshakes, or parameterized helpers for commands with encoded command/parameter fields. The implementation handles locking, register access, status decoding, and runtime PM.

## Dependencies
- `linux/types.h` for fixed-width integer types.
- Forward declarations for `drm_device` and `intel_uncore`.
- Display pcode interface type is referenced as an external object through included or transitive display headers in consumers.

## Integration Points
- Used by display, power-management, and platform initialization code.
- Bridges generic display code to i915-specific uncore mailbox access.
- Parameterized helpers are tailored for discrete graphics PCODE command formatting.

## Risks
- Timeout choices are caller-visible through `snb_pcode_write_timeout()` and `skl_pcode_request()`.
- The macro default timeout may be too short for slow commands if callers pick `snb_pcode_write()` incorrectly.
- Command field packing must match register definitions in the implementation.

## Test/Build Signals
- Link-time references verify that the implementation exports all declared functions.
- Runtime errors are surfaced as negative errno values by the implementation.
