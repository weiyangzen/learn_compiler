# Research: sources/linux/drivers/gpu/host1x/hw/hw_host1x08_uclass.h

## Purpose
Defines host1x08 host1x class register offsets and field builders used inside command streams.

## Important APIs/data structures
Exposes preprocessor macros and/or static inline helpers for increment/wait syncpoint, waitbase, load syncpoint base, indirect offset, and HW6+ 32-bit payload/wait registers where available.

## Control flow
The file has no runtime control flow; it is consumed at compile time so shared hardware C files can emit the correct MMIO offsets and bitfield masks for this generation.

## Dependencies
Depends on Linux bit helpers/types being included by the aggregate hardware header and on naming consistency with the shared hardware implementation files.

## Integration points
Included through the generation aggregate hardware header and used by opcode construction in `opcodes.h` and command emission in `channel_hw.c`.

## Risks
These constants are hardware contracts. A wrong offset or mask compiles cleanly but can break command submission, interrupts, protection, or debug inspection at runtime.

## Test/build signals
Build signal is successful macro resolution in all shared hardware helpers for the generation. Runtime signal is correct register programming on matching SoCs.
