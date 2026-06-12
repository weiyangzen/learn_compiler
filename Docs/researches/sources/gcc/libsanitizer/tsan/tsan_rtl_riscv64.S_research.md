# Research: sources/gcc/libsanitizer/tsan/tsan_rtl_riscv64.S

## Purpose
Implements RISC-V64 assembly interceptors for `setjmp`, `_setjmp`, `sigsetjmp`, and `__sigsetjmp` so ThreadSanitizer can snapshot thread state before control flow is non-locally resumed.

## Important APIs/Data Structures
- Key APIs/symbols: `ASM_SYMBOL_INTERCEPTOR`.

## Control Flow
Each interceptor saves the link register, frame pointer, and original arguments, calls `__tsan_setjmp` with the logical stack pointer, restores the call-preserved state, and tail-jumps into the real libc routine stored by the interception layer.

## Dependencies
Visible source dependencies: `"sanitizer_common/sanitizer_asm.h"`.

## Integration Points
This file depends on the `interception` runtime providing `real_*jmp` slots and on the C++ runtime side exporting `__tsan_setjmp`. It is selected only on the RISC-V64 build, but it has to match the same ABI contract used by the generic TSan setjmp/longjmp handling.

## Risks
Any ABI mismatch here corrupts registers, unwind info, or saved stack state, which can surface as broken longjmp tracking or crashes far away from the interception point. The hand-written CFI annotations are part of the contract for debuggers and unwinding.

## Test/Build Signals
The main build signal is architecture-specific assembly success together with correct symbol export names from `sanitizer_asm.h`. Runtime validation usually comes from setjmp/longjmp-heavy TSan tests passing on RISC-V targets.
