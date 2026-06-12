# Research: sources/llvm-project/libc/src/signal/linux/__restore.cpp

## Purpose
Implements the hidden Linux __restore_rt trampoline used as a signal restorer when vDSO rt_sigreturn is unavailable.

## Important APIs/Data Structures
Exports extern "C" void __restore_rt() with hidden visibility and no_sanitize attributes.

## Control Flow
__restore_rt performs one raw SYS_rt_sigreturn syscall through syscall_impl. It intentionally has no ordinary control path after the syscall because the kernel restores the interrupted context.

## Dependencies
Includes "src/__support/OSUtil/syscall.h", "src/__support/macros/config.h", <sys/syscall.h>; depends on syscall_impl, SYS_rt_sigreturn, and the special compile options declared in linux/CMakeLists.txt.

## Integration Points
signal_utils.h references __restore_rt when building KernelSigaction for sigaction registrations that need SA_RESTORER.

## Risks
This function must not allocate stack or be instrumented. Sanitizer constructors, frame pointers, or ordinary prologue changes could violate the signal-return ABI.

## Test/Build Signals
The build target compiles with -fomit-frame-pointer, -Wframe-larger-than=0, high optimization, and sanitizer suppression; successful compilation is the primary signal.
