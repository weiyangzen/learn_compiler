# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/symbolizer/sanitizer_wrappers.cpp

## Purpose
`sanitizer_wrappers.cpp` supplies libc and pthread wrapper functions for the internal symbolizer object so LLVM symbolizer code uses sanitizer interceptors or sanitizer internal syscalls in process-safe ways.

## Important APIs/Data Structures
It defines wrappers for `open`, `close`, `stat`, `lstat`, `fstat`, `__xstat`, `__lxstat`, `__fxstat`, `strlen`, `mmap`, and macro-generated wrappers for `read`, `pread`, `pread64`, `realpath`, several pthread mutex/key/once operations, and `pthread_sigmask`.

## Control Flow
Direct wrappers call `__sanitizer::internal_*` functions and translate sanitizer error returns into `errno`. Macro-generated interceptors prefer weak `__interceptor_*` symbols when present and otherwise call the next dynamic symbol through `dlsym(RTLD_NEXT, ...)`.

## Dependencies
The file depends on POSIX headers, `dlfcn.h`, `errno.h`, `fcntl.h`, `unistd.h`, C++ tuple type extraction, sanitizer internal syscall symbols, and weak-symbol support.

## Integration Points
It is compiled into the internal symbolizer object by `build_symbolizer.sh`, preventing sanitizer reports from recursively using intercepted libc functions in unsafe ways.

## Risks
The `open` wrapper uses `if (flags | O_CREAT)`, which always takes the varargs path and is intentional only if callers supply a mode or the behavior is tolerated. Fallback `dlsym(RTLD_NEXT)` can recurse or fail if dynamic linker state is compromised. Wrapper signatures must stay ABI-compatible with libc.

## Test/Build Signals
Build signals include undefined symbol checking against `global_symbols.txt`. Runtime signals are symbolizer file reads and pthread initialization working under sanitizer interception without deadlocks or incorrect `errno` propagation.
