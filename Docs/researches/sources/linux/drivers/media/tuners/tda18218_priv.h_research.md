# Research: sources/linux/drivers/media/tuners/tda18218_priv.h

## Purpose
Defines the private TDA18218 register map and driver state used by `tda18218.c`.

## Important APIs/Data Structures
The header enumerates register addresses from `R00_ID` through `R3A_FMAX2` and defines `TDA18218_NUM_REGS` as 59. `struct tda18218_priv` contains the public config pointer, I2C adapter pointer, cached IF frequency, and a `regs[TDA18218_NUM_REGS]` shadow array.

## Control Flow
This file has no executable flow. The register constants structure all read/write operations in `tda18218.c`, and the shadow register array is initialized from chip defaults during attach, then used for read-modify-write composition.

## Dependencies
Includes the public `tda18218.h` for config and DVB/I2C type context.

## Integration Points
Private to the TDA18218 implementation. The register names are the shared vocabulary between init, sleep, and set-params logic.

## Risks
Register constants must match the silicon datasheet; wrong offsets corrupt tuning. The shadow array can diverge from hardware if writes are not reflected locally or if hardware changes volatile fields.

## Test/Build Signals
Build catches missing constants referenced by the C file. Runtime signals are successful ID read, full-register initialization, and working tune sequences using these offsets.
