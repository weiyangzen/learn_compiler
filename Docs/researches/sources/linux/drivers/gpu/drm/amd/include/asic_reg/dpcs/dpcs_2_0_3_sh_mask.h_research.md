# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_2_0_3_sh_mask.h

## Purpose

This header is the generated shift/mask companion for DPCS 2.0.3 register definitions. It names the bit positions and bit masks for fields inside DPCSTX and RDPCSTX registers so AMDGPU display code can construct, extract, and update register values without hard-coding bit arithmetic at call sites.

The file is data-only. It does not define addresses; it expects offset macros from a matching DPCS offset header. Its field definitions cover both instance 0 and instance 1 for the DPCSTX and RDPCSTX blocks, plus DPCSSYS CR access aliases.

## Important APIs/Data Structures

The API is a large set of `#define` constants with two naming patterns:

- `<REGISTER>__<FIELD>__SHIFT` gives the field's least-significant bit position.
- `<REGISTER>__<FIELD>_MASK` gives the pre-shifted bit mask for the field.

Important register families include:

- DPCSTX TX clock control fields such as `DPCS_SYMCLK_GATE_DIS`, `DPCS_SYMCLK_EN`, and clock-on status bits.
- DPCSTX TX control fields for PLL update request/pending, data swap/order inversion, FIFO enable/start, FIFO read-start delay, and soft reset.
- DPCSTX CBUS and interrupt fields for command delay, soft reset, FIFO overflow/error status, clear bits, and masks.
- DPCSTX PLL update address/data fields and debug/test-debug fields for debug configuration.
- RDPCSTX control fields for CBUS/SRAM/TX soft reset, per-lane FIFO enable, FIFO start, and FIFO delay.
- RDPCSTX clock fields for external refclk, per-lane `SYMCLK_DIV2` enables, SRAM clock gate/enable/status, and SRAM clock bypass.
- RDPCSTX interrupt fields for register FIFO overflow, DPALT disable/4-lane toggle status and clears, TX lane FIFO errors, and corresponding masks.
- RDPCSTX PHY control fields for PHY resets, power gating, DPALT mode, loopback controls, per-lane TX reset/disable/data/handshake, termination, inversion, link rate/width/pstate, MPLLB fractional/SSC settings, PLL dividers, calibration, and HDMI-related divisors.
- RDPCSTX fuse fields for per-lane EQ trims and MPLLB/DCO trim values.
- DPCSSYS CR address/data field aliases for indirect register access.

The file has no structs or functions; all semantics are encoded in macro names and numeric constants.

## Control Flow

There is no direct control flow. The intended use pattern is:

1. Consumer code reads or prepares a register value using an offset from the companion offset header.
2. It uses `FIELD_MASK` and `FIELD__SHIFT` macros to clear, encode, or decode one or more fields.
3. It writes the resulting value back to the selected hardware register.
4. Status paths use masks to test latched state or acknowledgement fields; control paths use masks to set reset, clock, FIFO, PLL, and interrupt bits.

Several field groups imply hardware sequencing even though this header does not implement it. Examples include asserting and deasserting soft reset bits, enabling clocks and polling clock-on bits, requesting PLL updates and observing pending/ack fields, enabling TX FIFOs before start, and coordinating per-lane request/ack bits in `RDPCSTX_PHY_CNTL3`.

## Dependencies

This file has no C includes. It depends conceptually on:

- The matching DPCS 2.0.3 offset map for register addresses.
- AMDGPU register helper macros/functions that know how to combine field masks and shifts into MMIO writes.
- Hardware documentation or generated register database consistency, because the header itself cannot validate field meaning.

The include guard `_dpcs_2_0_3_SH_MASK_HEADER` protects the macro definitions from duplicate inclusion.

## Integration Points

This header integrates wherever DPCS 2.0.3 register fields are programmed:

- Display PHY initialization and teardown can use reset, power, clock, PLL, and SRAM fields.
- DisplayPort link setup can use lane enable, lane reset, lane rate/width, TX data enable, and FIFO fields.
- USB-C/DP alternate-mode handling can use DPALT disable, 4-lane mode, and toggle interrupt fields.
- Error and interrupt handling can use FIFO overflow/error status, clear, and mask fields.
- Board/ASIC trim paths can read or apply fuse fields for lane equalization and PLL tuning.
- Debug tooling or bring-up code can use debug configuration and test-debug data fields.

The DPCSTX0/DPCSTX1 and RDPCSTX0/RDPCSTX1 definitions are mostly repeated with instance-specific prefixes, allowing consumer code to select a register family based on the active transmitter instance.

## Risks

- Shift/mask mismatch can silently corrupt unrelated bits in the same register.
- Some names contain repeated `MASK` tokens, such as fields named `...ERROR_MASK` producing macros ending in `_MASK_MASK`; consumers must distinguish the field name from the generated suffix.
- This header includes masks for fields whose offset macros may not appear in the DPCS 2.0.3 offset file, notably debug or later-generation-looking fields; consumers need matching address availability before using such fields.
- Status, clear, and mask bits are adjacent in several interrupt registers. Confusing them can either miss interrupts or clear latched events unintentionally.
- Reset, PLL, clock, and PHY lane fields often require hardware sequencing and polling; direct bit writes without the expected ordering can hang link training or leave PHY state inconsistent.
- Because all constants are macros, the compiler provides no type distinction between masks for different registers or instances.

## Test/Build Signals

Build-level signals:

- Consumers compile only if the expected field macros exist and do not collide with other included ASIC headers.
- Preprocessor inclusion can catch duplicate guard or naming regressions only indirectly.

Runtime and integration signals:

- Display bring-up on DPCS 2.0.3 hardware should validate clock enable/status fields, reset release, FIFO start, and link training.
- Interrupt tests should exercise FIFO error, DPALT toggle, clear, and mask handling.
- Suspend/resume and hotplug tests are important because they revisit clocks, PHY resets, lane enables, and interrupt masks.
- PHY/link-rate tests across lane counts and DP/HDMI-related modes can reveal incorrect lane, MPLL, and DPALT field programming.
