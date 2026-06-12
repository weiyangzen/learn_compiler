# Research: sources/linux/drivers/gpu/drm/radeon/cikd.h

## Purpose

`cikd.h` is the broad CIK hardware-definition header for the Radeon driver. It collects golden values, register addresses, bitfield helpers, packet constructors, event opcodes, SDMA packet definitions, and UVD/VCE/ATC constants needed to program CIK GPUs.

## Important APIs/Data Structures

- Power-management and clocking definitions cover SMC, DPM, thermal/fan, PLL, display-gap, voltage, and clock-gating registers.
- Memory/VM definitions cover VM L2 controls, VM context controls, invalidate registers, memory-controller timing/configuration, HDP coherency/flush registers, and aperture/ATC controls.
- Command processor definitions cover CP/ME/MEC/HQD registers, queue/doorbell fields, interrupts, scratch registers, and clear-state/preamble packet constants.
- PM4 helpers include packet type constants, `PACKET0()`, `PACKET2()`, `PACKET3()`, and `PACKET3_COMPUTE()`, plus many `PACKET3_*` opcodes and field helpers.
- SDMA definitions include instance offsets, ucode/control/ring/IB registers, `SDMA_PACKET()`, SDMA opcodes, sub-opcodes, and extra-bit helpers.
- Multimedia constants define UVD and VCE register addresses and VCE command words.

## Control Flow

There is no executable control flow. Runtime code includes this header to build register values and command packets. For example, SDMA code uses `SDMA_PACKET()` and `SDMA_OPCODE_*` to emit DMA commands; graphics setup uses CP/PM4 packet definitions and register addresses; VM code writes VM context and invalidate registers; power-management code uses clock, thermal, and SMC bitfields.

## Dependencies

The header assumes low-level integer and bitfield helper macros are already available where needed, including `REG_SET()` for some PM4 helpers. It is protected by `CIK_H`, despite sharing a similar guard name with other CIK headers. The definitions depend directly on the CIK ASIC register map and command processor packet format.

## Integration Points

`cik_sdma.c` consumes the SDMA register and packet definitions for firmware loading, ring setup, packet emission, and VM flushes. CIK graphics, compute, power-management, memory-controller, display, UVD, and VCE implementation files can include this header to program the same hardware blocks consistently. Clear-state and blit data tables are conceptually tied to the PM4/context-register definitions here even when they store precomputed literal packet words.

## Risks

This file is large and hardware-coupled; any incorrect address, mask, shift, or opcode can produce silent hardware misprogramming. Some macro names are generic and can collide with other Radeon generation headers if included carelessly. A few names appear duplicated for compatibility, so consumers must avoid assuming each define is unique documentation. Packet builders do not validate counts, register ranges, or value widths at compile time. Endian, alignment, and VMID assumptions are enforced by callers rather than the macros themselves.

## Test/Build Signals

Build signals include successful compilation of CIK implementation files that use these register and packet macros. Runtime validation is distributed across the driver: successful firmware loading, SDMA ring tests, graphics command submission, VM invalidation, power-management transitions, display/UVD/VCE operation, and lack of GPU faults indicate the definitions align with hardware. Failures are often localized by which register family or packet opcode the failing path uses.
