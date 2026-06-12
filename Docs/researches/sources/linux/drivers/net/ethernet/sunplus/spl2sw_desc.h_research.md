# Research: sources/linux/drivers/net/ethernet/sunplus/spl2sw_desc.h

## Purpose
This header exposes the Sunplus descriptor lifecycle API to the rest of the driver.

## Important APIs/Data Structures
It declares RX flush/clean/init helpers, TX clean/init helpers, combined clean/free/init helpers, and the coherent descriptor allocation helper. All APIs take `struct spl2sw_common *`, whose definition comes from `spl2sw_define.h`.

## Control Flow
The header has no executable flow. It defines the call surface used by probe, remove, MAC reset, and descriptor setup code.

## Dependencies
It depends on the caller including the common Sunplus definitions before using these prototypes, because `struct spl2sw_common` is not forward-declared here.

## Integration Points
`spl2sw_driver.c` uses `spl2sw_descs_init()` and `spl2sw_descs_free()` during probe/remove. `spl2sw_mac.c` uses `spl2sw_rx_descs_flush()` during software reset. The implementation is in `spl2sw_desc.c`.

## Risks
The header exposes low-level lifecycle operations without documenting ordering constraints. Calling clean/free while NAPI or interrupts are active would race with descriptor users, so consumers must keep stop/remove ordering correct.

## Test/Build Signals
Build failures in Sunplus files would reveal prototype drift. Runtime validation is indirect through successful descriptor initialization, traffic, reset, and teardown paths.
