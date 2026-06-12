# Research: sources/linux/drivers/reset/reset-simple.c

## Purpose
Implements a reusable simple MMIO bit-based reset controller and registers a built-in platform driver for several SoCs with similar register layout.

## Important APIs/Data Structures
The shared `reset_simple_ops` is exported for other drivers. `struct reset_simple_devdata` supplies optional register offset, reset count, active-low semantics, and status polarity. The implementation operates on `struct reset_simple_data` from `linux/reset/reset-simple.h`.

## Control Flow
Assert/deassert call `reset_simple_update()`, which computes bank and bit from the reset ID, serializes with a spinlock, reads the 32-bit register, sets or clears the bit according to polarity, and writes back. `.reset` asserts, waits `reset_us`, and deasserts if pulse timing is configured. Probe maps the MMIO resource, applies match data, offsets the base, and registers the controller.

## Dependencies
Depends on MMIO accessors, platform resources, OF matching, spinlocks, delay helpers, reset-controller core, and the reset-simple public header.

## Integration Points
Used directly by compatible strings such as STM32 RCC, Allwinner clock reset, Intel Stratix10 reset manager, Aspeed LPC reset, Synopsys high/low reset, and Sophgo reset blocks. Other files reuse `reset_simple_ops`.

## Risks
Read-modify-write assumes reset registers are normal R/W bits. The status polarity calculation must match hardware or consumers get inverted state.

## Test/Build Signals
Build should confirm `reset_simple_ops` exports for dependent drivers. Runtime signals are valid reset counts from resource size or match data and correct bit transitions under concurrent consumers.
