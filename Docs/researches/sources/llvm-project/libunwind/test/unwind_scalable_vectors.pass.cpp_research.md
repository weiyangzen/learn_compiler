# Research: sources/llvm-project/libunwind/test/unwind_scalable_vectors.pass.cpp

## Purpose

This test checks RISC-V unwinding through a frame that spills scalable vector registers or VLENB-sized stack objects.

## Important APIs and Data Structures

It uses `unw_context_t`, `unw_cursor_t`, `unw_getcontext`, `unw_init_local`, `unw_step`, and RISC-V vector type `__rvv_int32m1_t` when `__riscv_vector` is defined.

## Control Flow

With vector support, `foo` defines a vector through inline asm, calls `stepper`, then uses the vector so it remains live across the call and triggers spill/reload. `stepper` initializes a cursor and asserts that stepping into and past `foo` both succeed. Without vector support, `main` returns success immediately.

## Dependencies

The test requires a RISC-V64 target and compiler support for the RISC-V vector extension to exercise the main path.

## Integration Points

It validates DWARF CFA handling for scalable-vector-sized stack adjustments and RISC-V register/context unwinding.

## Risks

The active coverage is conditional on `__riscv_vector`; non-vector builds only prove graceful compile/run. Compiler allocation decisions affect whether the intended spill occurs.

## Test and Build Signals

Passing vector builds satisfy both `unw_step` assertions. Non-vector builds return 0 through the fallback `main`.
