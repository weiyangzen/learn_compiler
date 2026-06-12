# Research: sources/linux/drivers/gpu/host1x/hw/hw_host1x05_sync.h

## Purpose
Defines host1x05 syncpoint, interrupt, waitbase, command FIFO peek, timeout, and mlock register helpers.

## Important APIs/data structures
Exposes preprocessor macros and/or static inline helpers for SYNCPT value, threshold status/enable/disable, syncpoint base, CPU increment, CB/FIFO peek, timeout, and mlock owner fields.

## Control flow
The file has no runtime control flow; it is consumed at compile time so shared hardware C files can emit the correct MMIO offsets and bitfield masks for this generation.

## Dependencies
Depends on Linux bit helpers/types being included by the aggregate hardware header and on naming consistency with the shared hardware implementation files.

## Integration points
Included through the generation aggregate hardware header and used by syncpoint core, interrupt hardware ops, legacy CDMA teardown, and debug output.

## Risks
These constants are hardware contracts. A wrong offset or mask compiles cleanly but can break command submission, interrupts, protection, or debug inspection at runtime.

## Test/build signals
Build signal is successful macro resolution in all shared hardware helpers for the generation. Runtime signal is correct register programming on matching SoCs.
