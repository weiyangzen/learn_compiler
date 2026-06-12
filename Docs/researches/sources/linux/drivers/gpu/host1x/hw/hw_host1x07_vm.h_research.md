# Research: sources/linux/drivers/gpu/host1x/hw/hw_host1x07_vm.h

## Purpose
Defines host1x07 VM-local channel and syncpoint register offsets for newer virtualized host1x generations.

## Important APIs/data structures
Exposes preprocessor macros and/or static inline helpers for channel DMA registers with high address halves, command FIFO/status registers, stream ID, syncpoint increment/status/threshold, and channel assignment registers.

## Control flow
The file has no runtime control flow; it is consumed at compile time so shared hardware C files can emit the correct MMIO offsets and bitfield masks for this generation.

## Dependencies
Depends on Linux bit helpers/types being included by the aggregate hardware header and on naming consistency with the shared hardware implementation files.

## Integration points
Included through the generation aggregate hardware header and used by CDMA hardware ops, channel stream-ID setup, interrupt ops, debug ops, and syncpoint channel ownership.

## Risks
These constants are hardware contracts. A wrong offset or mask compiles cleanly but can break command submission, interrupts, protection, or debug inspection at runtime.

## Test/build signals
Build signal is successful macro resolution in all shared hardware helpers for the generation. Runtime signal is correct register programming on matching SoCs.
