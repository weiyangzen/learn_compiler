# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_rtl_amd64.S

## Purpose
This x86_64 assembly file intercepts `setjmp`, `_setjmp`, `sigsetjmp`, and platform-specific `__sigsetjmp` variants so TSan can record the caller stack pointer before libc saves jump state.

## Important APIs/Data Structures
The central hook is hidden `__tsan_setjmp`. The file declares interception storage for real libc setjmp symbols, with NetBSD-specific symbol names. It uses sanitizer assembly macros for hidden symbols, interceptor names, function type/size, CFI, CET endbr, and no-exec-stack metadata.

## Control Flow
Each interceptor pushes incoming arguments, computes the caller SP using platform-specific stack offsets, calls `__tsan_setjmp(sp)`, restores arguments, clears `%eax` as required for variadic/calling convention cleanliness, and tail-jumps to the real libc function pointer or Apple symbol.

## Dependencies
The file depends on `sanitizer_common/sanitizer_asm.h` and x86_64 AT&T assembly syntax. Branches cover Linux, Apple, FreeBSD, and NetBSD.

## Integration Points
Setjmp metadata recorded by `__tsan_setjmp` is used by TSan longjmp handling to repair shadow stack state. Interception initialization must populate the real libc function pointer storage for non-Apple targets.

## Risks
Stack offset differences by OS are critical. Any missed argument restore or bad CFI can break setjmp semantics or unwinding. NetBSD alternate symbol names must stay synchronized with libc ABI.

## Test/Build Signals
Signals include successful x86_64 assembly across supported OSes, setjmp/_setjmp/sigsetjmp tests, longjmp across instrumented frames, and unwinder tests that validate CFI after interception.
