# Research: sources/gcc/libsanitizer/hwasan/hwasan_setjmp_riscv64.S

## Purpose
Implements the RISCV64 `setjmp`/`sigsetjmp` interceptor path required by HWASan so saved contexts reflect the interrupted caller exactly and longjmp stack-tag cleanup can target the right destination frame.

## Important APIs/data structures
Defines wrapped `setjmp` and `sigsetjmp` entry points plus sanitizer trampolines and aliases. The code writes the platform `jmp_buf` state manually: return address, callee-saved integer registers, stack pointer, and optionally floating-point saved registers `fs0-fs11` when the ABI uses double-precision floating-point.

## Control flow
`setjmp` clears the save-mask argument and tail-calls `sigsetjmp`. `sigsetjmp` serializes register state to the buffer pointed to by `x10`, then tail-calls `__sigjmp_save`. The use of tail control flow avoids building an extra frame, preserving the original call context as required for correct stack restoration.

## Dependencies
Build is gated by `HWASAN_WITH_INTERCEPTORS`, `__riscv`, and `__riscv_xlen == 64`. The file includes sanitizer assembly helpers and branches on the floating-point ABI macros. Unsupported ABI combinations fail the build explicitly with `#error`.

## Integration points
Integrates with the interceptor implementation through `__sigjmp_save` and with the broader HWASan longjmp story through the public `__hwasan_handle_longjmp` API. `_setjmp` and `__sigsetjmp` aliases ensure libc entry points route through this wrapper when interception is enabled.

## Risks
This code is highly ABI-sensitive. Incorrect slot ordering, floating-point ABI assumptions, or symbol aliasing would break `setjmp` state restore in ways that are difficult to diagnose. Because there is no prologue frame, even minor assembler changes must preserve the no-stack-adjustment contract.

## Test/build signals
Key signals are the compile-time ABI guard and successful linkage of the alias/trampoline symbols. The explicit unsupported-case `#error` is a positive maintenance signal: unsupported RISCV ABIs fail loudly instead of silently mis-saving register state.
