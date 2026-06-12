# Research: sources/llvm-project/libunwind/test/set_non_null_pc_outside_of_function_cfi_bounds.pass.cpp

## Purpose

This test ensures `unw_set_reg` permits setting a non-null IP outside the current function's CFI bounds, preserving compatibility with JIT-style handlers.

## Important APIs and Data Structures

It uses `unw_context_t`, `unw_cursor_t`, `unw_getcontext`, `unw_init_local`, `unw_get_reg`, `unw_set_reg`, `UNW_REG_SP`, and `UNW_REG_IP`. Pointer-authenticated builds resign the unrelated function pointer as a return address.

## Control Flow

`main` initializes a cursor, obtains a pointer to `unrelated_function`, signs it on ptrauth platforms, calls `unw_set_reg` for `UNW_REG_IP`, and aborts unless it returns `UNW_ESUCCESS`.

## Dependencies

The test requires AArch64, s390x, x86_64, or arm64e and excludes Windows, ASan, and MSAN. It depends on libunwind's debug-only/logging approach to CFI-bound violations rather than hard failure.

## Integration Points

It directly covers the special IP-setting branch in `libunwind.cpp`.

## Risks

The tested behavior is intentionally permissive for JIT compatibility, but strict enforcement would break this test. Pointer-authentication signing must match libunwind's expected discriminator.

## Test and Build Signals

Passing means `unw_set_reg` succeeds. Any non-success return or abort indicates an API compatibility regression.
