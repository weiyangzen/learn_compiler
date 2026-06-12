# Research: sources/linux/drivers/iio/adc/xilinx-xadc.h

## Purpose

This header defines the shared state, variant operations, event prototypes, locking helpers, and hardmacro register constants used by the Xilinx XADC core and event implementation.

## Important APIs/Data Structures

- `struct xadc` stores MMIO base, clock, variant ops, threshold cache, data buffer, IIO triggers, external mux mode, Zynq alarm masks, delayed work, mutex, spinlock, and completion.
- `struct xadc_ops` defines variant callbacks for ADC register read/write, setup, alarm updates, DCLK rate, and interrupt handling, plus flags, type, and temperature conversion constants.
- `enum xadc_external_mux_mode` and `enum xadc_type` describe firmware and hardware variants.
- Inline helpers `_xadc_read_adc_reg()`, `_xadc_write_adc_reg()`, `xadc_read_adc_reg()`, and `xadc_write_adc_reg()` centralize mutex-protected register access.

## Control Flow

The header does not execute standalone logic, but it enforces the core access pattern: unlocked helpers assert the XADC mutex is already held, while public helpers take and release it around the variant `ops` callbacks. It also provides prototypes for event functions implemented in `xilinx-xadc-events.c` and called from `xilinx-xadc-core.c`.

## Dependencies

It depends on Linux interrupt, mutex, and spinlock declarations, plus forward declarations for IIO, clocks, and platform devices. Register constants match the Xilinx XADC hardmacro register map and are consumed by both the core and event files.

## Integration Points

This is the contract between the core driver, hardware-specific ops, and event code. It exposes alarm masks, threshold IDs, sequencer modes, configuration bits, and channel register addresses used to build IIO channels and service sysfs reads/writes.

## Risks

The lock contract is subtle: direct calls to underscored helpers require the mutex. Register constants are hardware ABI values, so mistakes affect all variants. `struct xadc` mixes mutex-protected data, spinlock-protected interrupt fields, and delayed work state, making ownership rules important for changes.

## Test/Build Signals

Build signal is that both XADC C files compile against this header without type or prototype mismatches. Runtime validation is indirect through successful raw reads, event callbacks, sequencer programming, and interrupt unmask behavior.
