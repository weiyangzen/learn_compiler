# Research: sources/linux/drivers/gpu/host1x/hw/hw_host1x07_hypervisor.h

## Purpose
Defines host1x07 hypervisor register offsets for syncpoint protection, gather filters, command FIFO peek, command FIFO setup, and clock-gating override.

## Important APIs/data structures
Exposes preprocessor macros and/or static inline helpers for SYNCPT_PROT_EN, CH_KERNEL_FILTER_GBUFFER, CMDFIFO_PEEK, CMDFIFO_SETUP, and ICG override fields.

## Control flow
The file has no runtime control flow; it is consumed at compile time so shared hardware C files can emit the correct MMIO offsets and bitfield masks for this generation.

## Dependencies
Depends on Linux bit helpers/types being included by the aggregate hardware header and on naming consistency with the shared hardware implementation files.

## Integration points
Included through the generation aggregate hardware header and used by virtualized host1x setup, HW6+ debug FIFO peeking, gather filter enablement, and syncpoint protection.

## Risks
These constants are hardware contracts. A wrong offset or mask compiles cleanly but can break command submission, interrupts, protection, or debug inspection at runtime.

## Test/build signals
Build signal is successful macro resolution in all shared hardware helpers for the generation. Runtime signal is correct register programming on matching SoCs.
