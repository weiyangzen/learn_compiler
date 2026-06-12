# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_libc.h

## Purpose
This header declares the intercept-safe libc subset used inside sanitizer runtimes and intentionally avoids depending on other sanitizer headers beyond the foundational definitions file.

## Important APIs/Data Structures
- Extern "C" builtin-replacement entry points: `__sanitizer_internal_memcpy`, `__sanitizer_internal_memmove`, `__sanitizer_internal_memset`
- Inline aliases `internal_memcpy`, `internal_memmove`, `internal_memset`
- String, numeric, wide-char, and memory helper declarations
- File descriptor constants: `kInvalidFd`, `kStdinFd`, `kStdoutFd`, `kStderrFd`
- OS/thread/error helpers: `internal__exit`, `internal_sleep`, `internal_usleep`, `internal_getpid`, `internal_getppid`, `internal_dlinfo`, `internal_sched_yield`, `internal_iserror`

## Control Flow
Only the inline alias wrappers have behavior here. Everything else is a declaration contract for per-platform or common implementations.

## Dependencies
- `sanitizer_internal_defs.h` only; the header explicitly warns against including other sanitizer runtime headers

## Integration Points
This header is foundational for any sanitizer source that needs string or memory helpers without risking recursive interception. It is also the place where common file descriptor conventions are standardized.

## Risks
- The "do not include other sanitizer headers" rule is important; violating it would defeat the goal of keeping this layer maximally portable and low-level.
- Several declared OS helpers are platform-specific and depend on separate implementations outside this file.

## Test/Build Signals
- The header comment is an explicit build constraint.
- Inline aliases route all internal callers through the sanitizer-owned implementations, which is a design signal that libc interposition avoidance is deliberate and pervasive.
