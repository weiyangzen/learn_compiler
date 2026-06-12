# Research: sources/linux/drivers/media/pci/intel/ipu6/ipu6-platform-buttress-regs.h

## Purpose
This header defines IPU6 buttress register offsets and bitfields. The buttress block covers power state, frequency control, firmware reset/authentication IPC, interrupt status, secure mode, camera mask, fabric commands, and TSC registers.

## Important APIs/Data Structures
The file is macro-only. Key groups include ISYS/PSYS frequency-control registers and masks, power-state masks and enumerated FSM values, security/authentication bits, firmware source registers, ISR bits and interrupt masks, CSE/ISH IPC doorbell and data registers, fabric command bits, and TSC low/high registers.

## Control Flow
Consumers read and write these offsets through `readl()`/`writel()` to start power transitions, configure workpoint ratios, authenticate firmware, handle buttress-level interrupts, perform IPC with CSE/ISH, and synchronize/read timestamps.

## Dependencies
The header only depends on `linux/bits.h` for `BIT()` and `GENMASK()`.

## Integration Points
`ipu6.c` uses buttress control and SKU fields during PCI probe, PM resume, and arbitration setup. `ipu6-isys.c` uses fabric control/LTR-related programming and TSC synchronization through buttress helpers. Buttress implementation files consume the IPC and interrupt definitions.

## Risks
Register offsets and bit meanings are hardware-contract values; using the wrong IPU6 generation's value can break power management or firmware authentication. Some macros duplicate shorter and longer names for the same offsets, so updates must keep aliases consistent.

## Test/Build Signals
Build signals are simple macro resolution. Runtime signals include successful firmware authentication, stable power-state transitions, expected ISR dispatch for ISYS/PSYS and CSE events, and valid TSC-derived buffer timestamps.
