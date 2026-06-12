# Research: sources/linux/drivers/bcma/core.c

## Purpose

`core.c` implements low-level enable/disable/clock/DMA control helpers for individual BCMA cores. It is the register-level power and reset manipulation layer used by higher-level BCMA initialization code.

## Important APIs/Data Structures

- Exported helpers:
  - `bcma_core_is_enabled()`
  - `bcma_core_disable()`
  - `bcma_core_enable()`
  - `bcma_core_set_clockmode()`
  - `bcma_core_pll_ctl()`
  - `bcma_core_dma_translation()`
- Internal helper `bcma_core_wait_value()` polls a register until masked bits match a target value or timeout.
- Operates on `struct bcma_device *core` and bus-level metadata accessed through `core->bus`.

## Control Flow

- `bcma_core_is_enabled()` checks IO control and reset bits to infer whether the target core clock/reset state is usable.
- `bcma_core_disable()` waits for reset status to quiesce, asserts reset, then programs requested IO control flags.
- `bcma_core_enable()` first disables the core, then forces the clock, deasserts reset, and finally leaves the core in clocked mode with requested flags.
- `bcma_core_set_clockmode()` is limited to ChipCommon/PCIe/802.11-type cores and toggles the high-throughput clock request bit, polling for the corresponding status when switching to fast mode.
- `bcma_core_pll_ctl()` sets or clears external-resource requests and, when enabling, polls for the requested status bits.
- `bcma_core_dma_translation()` derives the proper DMA translation constant from the bus host type and the core’s DMA capability bits.

## Dependencies

- Uses BCMA register accessors and constants from the public BCMA headers.
- Uses bus logging helpers from `bcma_private.h`.
- Relies on jiffies, polling delays, and low-level read/write operations.

## Integration Points

- Higher-level BCMA init code and per-core drivers use these helpers instead of open-coding reset or clock sequences.
- DMA translation output is consumed by DMA-capable BCMA clients that need host-specific address translation.

## Risks

- The code is timing- and hardware-state-sensitive. Bad delays or wrong register sequences can wedge cores or produce intermittent failures.
- `bcma_core_set_clockmode()` only supports a subset of core IDs and emits warnings otherwise; callers must respect those limits.
- Host-type handling in `bcma_core_dma_translation()` is narrow; unknown host types fall back to an error and `BCMA_DMA_TRANSLATION_NONE`.

## Test/Build Signals

- Exported symbols indicate these helpers are intended for wider subsystem use.
- Runtime validation comes from successful core bring-up/reset and expected timeout logging when hardware is not responding.
