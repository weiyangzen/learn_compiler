# Research: sources/llvm-project/libc/src/unistd/_exit.cpp

## Purpose
Implements the `_exit` process-termination entrypoint. This translation unit is deliberately tiny because the portable libc symbol should hand control directly to the OS utility layer that performs immediate process termination.

## Important APIs/Data Structures
The public API is `[[noreturn]] LLVM_LIBC_FUNCTION(void, _exit, (int status))`. The only data value it handles is the integer exit status, and the important implementation dependency is `internal::exit(status)` from `src/__support/OSUtil/exit.h`.

## Control Flow
`_exit` enters the libc namespace wrapper, receives the status argument, forwards it to the low-level OS utility, and never returns to its caller. There is no cleanup loop, errno path, allocation, or callback dispatch in this file.

## Dependencies
Direct includes are `src/unistd/_exit.h`, `src/__support/OSUtil/exit.h`, `src/__support/common.h`, `src/__support/macros/config.h`.

## Integration Points
Integrated with the declaration in `src/unistd/_exit.h`, the unistd build target for process termination, and the OS utility abstraction that hides platform-specific exit syscalls or runtime termination mechanisms.

## Risks
The primary risk is accidentally introducing code that can return or run inappropriate cleanup; `_exit` semantics require immediate process termination. The `[[noreturn]]` annotation and the support-layer call must stay aligned, otherwise callers and optimizer assumptions become unsafe.

## Test/Build Signals
Build signals are successful unistd target compilation and process-exit tests that observe exit status without normal cleanup. A useful behavioral signal is a child process invoking `_exit(status)` and the parent observing exactly that status while normal atexit-style cleanup is bypassed.
