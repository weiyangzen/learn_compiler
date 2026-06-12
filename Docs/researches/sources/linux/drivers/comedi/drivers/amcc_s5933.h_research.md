# Research: sources/linux/drivers/comedi/drivers/amcc_s5933.h

## Purpose
- Provides register offsets and bit definitions for the AMCC S5933 PCI controller.
- Serves as a shared hardware contract for Comedi drivers that use AMCC mailbox, interrupt, and DMA facilities.
- Encodes both PCI-facing operation registers and add-on-side register layouts in one header.

## Important APIs and Data Structures
- `AMCC_OP_REG_*` constants define mailbox, FIFO, DMA address/count, interrupt, and control/status register offsets.
- `INTCSR_*` macros describe PCI interrupt source/enable fields.
- `MCSR_NV_*` macros describe non-volatile RAM command semantics.
- `AINT_*`, `AGCSTS_*`, and bus-master helper macros encode add-on-side interrupt and DMA state bits.
- There are no functions or structs; the file is purely a macro namespace.

## Control Flow
- This header does not execute logic itself.
- Drivers include it to program DMA engines, interpret interrupt status, and acknowledge mailbox or transfer-complete events.
- In this source subset, `adl_pci9118.c` uses the AMCC mailbox/DMA macros directly, and `adv_pci1710.c` includes the header as part of its board-support stack.

## Dependencies
- Requires standard kernel integer types via `u32` sizing assumptions.
- Has no dependency on Comedi helper APIs directly.
- Is consumed by driver C files rather than built as a standalone translation unit.

## Integration Points
- Defines the shared vocabulary between AMCC-backed board drivers and the S5933 controller.
- Supports mailbox-style board protocols, DMA setup through `MWAR/MWTC`, and interrupt decoding via `INTCSR`/`AINT`.
- The include guard allows safe reuse across multiple driver files.

## Risks
- The footer comments explicitly say some bits are taken from “various different registers” and “need cleanup”, so the macro namespace is not strongly factored by register block.
- Because everything is raw preprocessor state, there is no type safety or register-access abstraction.
- Drivers that mix PCI-side and add-on-side macros need discipline to avoid using similarly named fields in the wrong context.

## Test/Build Signals
- This file is header-only and has no standalone module or unit-test signal.
- Build health is indirect: it is validated when dependent drivers compile and run.
- The include guard `_AMCC_S5933_H_` and the lack of inline code make it low-risk from a compilation-flow perspective.
