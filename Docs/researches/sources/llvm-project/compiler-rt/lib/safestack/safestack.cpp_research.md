# Research: sources/llvm-project/compiler-rt/lib/safestack/safestack.cpp

## Purpose
Implements SafeStack runtime support for allocating, setting up, and cleaning up per-thread unsafe stacks, plus intercepting thread creation so new pthreads receive unsafe stacks.

## Important APIs/Data Structures
Exports TLS `__safestack_unsafe_stack_ptr`, initializer `__safestack_init`, preinit pointer `__safestack_preinit` when available, and query APIs `__get_unsafe_stack_bottom`, `__get_unsafe_stack_top`, `__get_unsafe_stack_start`, and `__get_unsafe_stack_ptr`. Internal structures include per-thread `unsafe_stack_start/size/guard`, `tinfo`, `thread_stack_ll`, `thread_cleanup_key`, and interceptor initialization state.

## Control Flow
Initialization chooses the main unsafe-stack size from `RLIMIT_STACK` or a default, maps stack plus guard, protects the guard, sets the unsafe-stack pointer to the aligned top, creates a pthread cleanup key, and initializes interceptors. The `pthread_create` interceptor computes stack size/guard from attributes, allocates an unsafe stack, stores startup metadata at the end of it, and starts `thread_start`, which installs the unsafe stack and calls the user's routine. Cleanup delays unmapping exiting thread stacks until they are actually dead, using `tgkill`-style probing.

## Dependencies
Depends on platform wrappers in `safestack_platform.h`, utility checks/locking in `safestack_util.h`, interception macros, pthreads, resource limits, mmap/mprotect/munmap, and minimal libc memory functions. It provides sanitizer internal memcpy/memmove/memset aliases because interception headers can reference them.

## Integration Points
Linked into `clang_rt.safestack`. Compiler-generated SafeStack code reads/writes `__safestack_unsafe_stack_ptr`. The pthread interceptor ensures SafeStack works for threads created after initialization.

## Risks
Unsafe-stack allocation and cleanup are security-sensitive. Metadata is placed at the end of the allocated unsafe stack before thread start, so sizing/alignment mistakes are serious. Cleanup uses malloc/free and pthread mutexes while threads exit. Signal handling interception is currently only a pass-through placeholder, so signal unsafe-stack switching is not implemented here.

## Test/Build Signals
SafeStack runtime builds and tests that create pthreads, query unsafe-stack bounds, and verify guard pages are the main signals. Preinit/constructor startup should be validated on ELF and non-preinit platforms.

