# Research: sources/linux/drivers/gpu/drm/imagination/pvr_fw_meta.h

## Purpose
`pvr_fw_meta.h` exposes the small META-specific helper surface needed outside the META firmware implementation.

## Important APIs/data structures
It forward-declares `struct pvr_device` and declares `pvr_meta_cr_read32()`, which reads META registers through the META slave port and returns poll errors to callers.

## Control flow
External code calls `pvr_meta_cr_read32()` when it needs META register state that is not directly readable through normal Rogue control registers. The known consumer in this file set is firmware shutdown logic, which checks the META halt vector before deciding whether to wait for Garten idle.

## Dependencies
The header depends only on Linux integer types and the `pvr_device` forward declaration. The implementation depends on Rogue META slave-port registers and control-register polling.

## Integration points
`pvr_fw_startstop.c` includes this header for META-specific stop handling. The declaration isolates META register access from generic start/stop code without exposing the rest of the META firmware loader.

## Risks
The API is processor-specific and should only be used when `processor_type` is META. Callers must propagate timeout errors because failed slave-port access can indicate a hung firmware processor or device loss.

## Test/build signals
Build signals include correct inclusion from start/stop code without circular dependencies. Runtime signals include successful stop paths on META devices and timeout/error propagation when the slave port never becomes ready.
