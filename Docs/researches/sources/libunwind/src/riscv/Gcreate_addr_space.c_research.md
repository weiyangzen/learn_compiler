# Research: sources/libunwind/src/riscv/Gcreate_addr_space.c

## Purpose
Allocates a RISC-V remote address-space object. Its policy is intentionally narrow and accepts only little-endian targets.

## Important APIs/Data Structures
Main API is `unw_create_addr_space(unw_accessors_t *a, int byte_order)`. Important structure is heap-allocated `struct unw_addr_space` with its copied accessor table.

## Control Flow
Returns `NULL` in local-only builds. Otherwise it rejects any nondefault byte order other than `__LITTLE_ENDIAN`, allocates and zeroes the object, copies the accessor table, and returns it.

## Dependencies
Depends on `<stdlib.h>` and `unwind_i.h`.

## Integration Points
Used when callers want remote or synthetic RISC-V unwinding via custom accessors.

## Risks
Main risk is policy rigidity: big-endian RISC-V is simply unsupported here.

## Test/Build Signals
Build signal is simple compile-time gating. Runtime signal is successful remote unwinding against little-endian RISC-V targets.
