# Research: sources/linux/include/asm-generic/barrier.h

## Purpose
Provides generic memory-barrier, SMP-barrier, DMA-barrier, virtual-machine barrier, acquire/release, conditional-load, persistent-memory, and write-combining stop definitions for architectures that do not override them.

## Important APIs/Data Structures
Important macros include `mb`, `rmb`, `wmb`, `dma_mb`, `smp_mb`, `smp_store_release`, `smp_load_acquire`, `virt_mb`, `smp_acquire__after_ctrl_dep`, `smp_cond_load_relaxed`, `smp_cond_load_acquire`, `pmem_wmb`, `io_stop_wc`, and `smp_mb__after_switch_mm`.

## Control Flow
Preprocessor logic wraps architecture `__*` primitives with KCSAN instrumentation when present, otherwise falls back to compiler barriers or stronger generic barriers. SMP and non-SMP builds choose different implementations. Conditional-load macros spin until a condition is met.

## Dependencies
Includes compiler helpers, KCSAN checks, and `asm/rwonce.h`; expects `READ_ONCE`, `WRITE_ONCE`, `barrier`, `cpu_relax`, and type-checking helpers.

## Integration Points
Used throughout locking, atomics, device I/O, DMA, RCU, scheduler, persistent memory, and virtualization code.

## Risks
Barrier semantics are subtle. Too-weak fallbacks can create data races or device-ordering bugs; too-strong fallbacks can hurt performance. Architecture overrides must preserve instrumentation expectations.

## Test/Build Signals
Signals include LKMM litmus tests, KCSAN builds, SMP and UP builds, lock/RCU stress, and architecture boot tests involving DMA and device I/O.
