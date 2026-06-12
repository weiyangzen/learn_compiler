# Research: sources/libunwind/src/ia64/Gglobal.c

## Purpose
- This file defines the IA-64 backend's global unwind state and one-time architecture initialization routine.
- It centralizes backend-wide constants such as save ordering, debug register names, read-only register images, NaT encodings, and memory-pool setup.

## Important APIs/Data Structures
- The global object `unw` is a `struct ia64_global_unwind_state` containing the backend lock, save-order array, read-only register images, NaT encodings, and backend memory pools.
- The exported initializer `tdep_init()` is the entry point that fills those fields, initializes memory infrastructure, and ensures the local address space exists when supported.

## Control Flow
- `tdep_init()` blocks signals or interrupts through the generic lock helpers, checks the `tdep_init_done` flag, and returns early if another thread already completed initialization.
- On first run it calls `mi_init()`, creates reg-state and labeled-state mempools, seeds read-only FP values and NaT/Int representations in both endian orders, optionally initializes the local address space, and then marks initialization complete.

## Dependencies
- The file depends on `unwind_i.h` for the backend state structure, locking utilities, atomic initialization flag, and local-address-space hook.
- It also depends on generic memory-pool helpers and on platform signal-mask support through `unwi_full_mask` and the lock abstraction.

## Integration Points
- Every IA-64 public entry point that needs backend state eventually depends on this initializer having run, either directly or through lazy checks in cursor initialization paths.
- The memory pools initialized here are consumed heavily by `Gparser.c` for temporary and labeled unwind-state records.

## Risks
- Initialization correctness is concurrency-sensitive because misordering the atomic flag, lock, or local-address-space setup could expose partially initialized global data to other threads.
- The byte-level construction of FP constants and NaT encodings is architecture-specific and easy to break if the surrounding register representation changes.

## Test/Build Signals
- The main build signal is successful compilation with pthread-style lock initialization and atomic support.
- At runtime, stable one-time initialization and non-null memory-pool allocations are the meaningful signals; failures here would cascade into parser and cursor setup errors.
