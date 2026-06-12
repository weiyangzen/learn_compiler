# Research: sources/linux/tools/include/asm/barrier.h

## Purpose
Selects architecture memory barrier definitions and provides generic SMP barrier fallbacks for tools.

## Important APIs/data structures
Re-exports `mb`, `rmb`, `wmb` and defines fallback `smp_rmb`, `smp_wmb`, `smp_mb`, `smp_store_release`, and `smp_load_acquire` when absent.

## Control flow
Preprocessor branches include architecture barrier headers by target macro, then fill in missing SMP helpers with full barriers plus `READ_ONCE`/`WRITE_ONCE`.

## Dependencies
Includes `linux/compiler.h` and architecture barrier headers or `asm-generic/barrier.h`.

## Integration points
Used by MMIO, atomics, and lockless helper code in the tools include tree.

## Risks
Fallback release/acquire helpers use full barriers, which are conservative but may not match optimized kernel semantics. Include order must provide `READ_ONCE` and `WRITE_ONCE` through compiler headers.

## Test/build signals
Compile lockless and MMIO users for all supported architecture macros; behavioral verification requires concurrency stress tests in consuming code.
