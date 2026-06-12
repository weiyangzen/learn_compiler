# Research: sources/linux/drivers/char/xilinx_hwicap/buffer_icap.h

## Purpose
Declares the public interface of the BRAM-buffered HWICAP backend so the common frontend can call into it without knowing register-level details.

## Important APIs/Data Structures
- `buffer_icap_set_configuration(struct hwicap_drvdata *, u32 *data, u32 Size)`: backend write entry point.
- `buffer_icap_get_configuration(struct hwicap_drvdata *, u32 *data, u32 Size)`: backend readback entry point.
- `buffer_icap_get_status()` and `buffer_icap_reset()`: status/reset hooks required by the frontend.
- Dependency on `struct hwicap_drvdata` from `xilinx_hwicap.h`.

## Control Flow
This header has no runtime flow. Its role is to expose the four backend functions so `xilinx_hwicap.c` can populate `buffer_icap_config` and dispatch open/read/write operations through function pointers.

## Dependencies
- Linux type and device headers for the shared driver state types.
- `xilinx_hwicap.h` for `struct hwicap_drvdata` and common constants.
- Architecture I/O declarations through `<asm/io.h>`.

## Integration Points
The header binds `buffer_icap.c` to the frontend driver and any other source file that needs the backend hook table. It is specifically consumed by `xilinx_hwicap.c` when building the runtime configuration table.

## Risks
The interface is minimal, so signature drift between the header and implementation would break the subsystem quickly. The names also encode a specific hardware model, so accidental reuse for FIFO-backed devices would be conceptually wrong even if types line up.

## Test/Build Signals
The primary signal is clean compilation and linkage of `buffer_icap.c` with `xilinx_hwicap.c`. Any prototype mismatch or missing include dependency will fail at build time.
