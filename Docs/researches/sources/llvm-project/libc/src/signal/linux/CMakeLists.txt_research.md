# Research: sources/llvm-project/libc/src/signal/linux/CMakeLists.txt

## Purpose
Defines the Linux-specific LLVM libc signal build graph, including syscall-backed signal entrypoints and the internal signal_utils helper library.

## Important APIs/Data Structures
Declares add_header_library(signal_utils), add_object_library(__restore), and add_entrypoint_object targets for kill, raise, sigaction, sigaltstack, sigprocmask, pthread_sigmask, sigemptyset, sigaddset, signal, sigfillset, and sigdelset.

## Control Flow
CMake first builds signal_utils, then configures each exported entrypoint with its source, public implementation header, and dependency set. sigaction depends on __restore and signal_utils; set operations depend on signal_utils; mask operations depend on rt_sigprocmask wrappers.

## Dependencies
Depends on libc hdr types for sigset_t, siginfo_t, stack_t, struct_sigaction, Linux syscall headers, OSUtil syscall wrappers, vDSO support, ErrorOr, errno, and RawRwLock support.

## Integration Points
This file connects src/signal public declarations to Linux implementations and makes signal_utils the shared ABI adapter for Linux signal behavior.

## Risks
Incorrect dependencies can silently omit restorer code or signal mask helpers from an entrypoint. Compile options for __restore are unusually strict because rt_sigreturn must not allocate stack.

## Test/Build Signals
Build validation is target creation: each add_entrypoint_object must match a source/header pair and the __restore object uses -fomit-frame-pointer, -Wframe-larger-than=0, and sanitizer suppression to protect the signal trampoline.
