# Research: sources/llvm-project/libc/include/syscall.h

## Purpose
`sources/llvm-project/libc/include/syscall.h` is a compatibility wrapper for `<syscall.h>` that forwards users to LLVM libc's generated `<sys/syscall.h>` interface.

## Important APIs/Data Structures
The only local API surface is the include guard `LLVM_LIBC_SYSCALL_H` and the inclusion of `sys/syscall.h`; syscall number macros and declarations are owned by the forwarded header.

## Control Flow
Preprocessor control enters the guard, includes `sys/syscall.h`, and exits. There is no executable logic or local declaration list.

## Dependencies
It depends on the generated or installed `sys/syscall.h` being reachable on the include path.

## Integration Points
This wrapper supports code that includes the historical top-level `<syscall.h>` spelling while keeping the canonical syscall metadata in the `sys/` header spec.

## Risks
If `sys/syscall.h` generation or installation fails, this wrapper compiles but cannot satisfy user includes. Duplicate guard or include-path mistakes can also hide syscall macros unexpectedly.

## Test/Build Signals
Build signals are compile-only inclusion of `<syscall.h>` and `<sys/syscall.h>`. Test signals are availability of representative syscall macros through both include spellings.
