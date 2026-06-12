# Research: sources/linux/include/linux/average.h

## Purpose

`average.h` provides a macro for declaring fixed-precision exponentially weighted moving average helpers. It lets kernel code define small, type-specific EWMA structs and inline functions with compile-time precision and weight parameters.

## Important APIs and Data Structures

The only public API is `DECLARE_EWMA(name, _precision, _weight_rcp)`. It generates `struct ewma_<name>` with an `unsigned long internal` fixed-point accumulator, plus `ewma_<name>_init()`, `ewma_<name>_read()`, and `ewma_<name>_add()` helpers.

`_precision` is the number of fractional bits. `_weight_rcp` is the reciprocal of the new sample weight, so new samples have weight `1 / _weight_rcp` and old state has weight `1 - 1 / _weight_rcp`.

## Control Flow

The generated init function validates constant parameters and clears the accumulator. The read function returns the integer portion by shifting `internal` right by `_precision`.

The add function reads the current accumulator with `READ_ONCE()`. If the accumulator is nonzero, it computes the weighted update as `(((internal << weight_rcp) - internal) + (val << precision)) >> weight_rcp`, where `weight_rcp` is `ilog2(_weight_rcp)`. If the accumulator is zero, the first sample initializes it directly to `val << precision`. The result is stored with `WRITE_ONCE()`.

## Dependencies

The header includes `<linux/bug.h>`, `<linux/compiler.h>`, and `<linux/log2.h>`. It depends on `BUILD_BUG_ON()`, `BUILD_BUG_ON_NOT_POWER_OF_2()`, `READ_ONCE()`, `WRITE_ONCE()`, and `ilog2()`.

The macro requires `_precision` and `_weight_rcp` to be compile-time constants, `_precision <= 30`, and `_weight_rcp` to be a power of two.

## Integration Points

Consumers declare domain-specific EWMA types by invoking `DECLARE_EWMA()` in a header or source file, then embed `struct ewma_<name>` in their state and call generated helpers for initialization, sampling, and reading. The helper is suitable for lightweight moving averages in drivers and subsystems that need low overhead and no dynamic allocation.

## Risks

The generated helpers are not full synchronization primitives. `READ_ONCE()` and `WRITE_ONCE()` prevent compiler tearing/reordering around the single field but do not serialize multiple writers. Callers needing strong consistency must provide external locking or tolerate racing updates.

Overflow is another risk because the accumulator and shifted values are `unsigned long`. Large input values, high precision, or repeated updates can overflow. A zero internal value is treated as uninitialized, so an EWMA whose real state is exactly zero behaves like first-sample initialization on the next nonzero add.

## Test and Build Signals

Build signals include compile-time failures when precision or weight parameters are not constants, when precision exceeds 30, or when the reciprocal weight is not a power of two. Runtime signals include expected convergence for representative sample streams, correct first-sample initialization, and acceptable behavior under caller-provided locking or tolerated races. No build or test was run for this report.
