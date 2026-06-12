# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_syscall_linux_x86_64.inc

## Purpose
Implements raw Linux syscall dispatch for x86_64 sanitizer runtimes.

## Important APIs and Data Structures
Defines `SYSCALL(name)` as `__NR_name`, overloads `internal_syscall` templates for zero through six arguments, and defines `internal_iserror`.

## Control Flow
The syscall number is passed in `rax`, return value read from `rax`, and arguments are assigned according to the x86_64 Linux syscall ABI: `rdi`, `rsi`, `rdx`, `r10`, `r8`, and `r9`. Four-or-more-argument overloads explicitly move operands into `r10`, `r8`, and `r9` before executing `syscall`. Error handling checks for unsigned values in the `-4095..-1` range.

## Dependencies
The file depends on x86_64 inline assembly, Linux `__NR_*` syscall constants, sanitizer typedefs, and the compiler's interpretation of clobbers for `rcx`, `r11`, `memory`, and condition codes.

## Integration Points
This is the low-level syscall backend for shared sanitizer Linux code on x86_64. Callers use it for operations that must bypass libc wrappers or work before the interceptor/runtime environment is fully initialized.

## Risks
The register moves for arguments four through six are ABI-critical; incorrect constraints can corrupt syscalls. The template interface accepts arbitrary types and casts to `u64`, so pointer and signed argument handling depends on callers passing compatible values. `internal_iserror` is Linux-specific and should not be reused for libc-style syscall wrappers.

## Test and Build Signals
x86_64 Linux sanitizer builds and routine sanitizer test suites strongly exercise this file. Focused signals include mmap, madvise, futex, file descriptor, signal setup, and failing syscall tests verifying returned internal errno values.
