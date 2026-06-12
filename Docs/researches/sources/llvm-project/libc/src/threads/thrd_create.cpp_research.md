# Research: sources/llvm-project/libc/src/threads/thrd_create.cpp

## Purpose
This implementation provides the Linux/platform LLVM libc entrypoint thrd_create for the threads area, translating libc calls into the local support-layer operation or syscall.

## Important APIs/Data Structures
- Primary functions: `thrd_create` (LLVM_LIBC_FUNCTION) returns `int` with parameters `thrd_t * th, thrd_start_t func, void *arg`.
- Compile-time layout checks (`static_assert`) are used to keep public C types ABI-compatible with internal support classes.

## Control Flow
- Public opaque C objects are reinterpreted as internal support types, with static layout checks guarding that cast.

## Dependencies
- Local LLVM libc/support includes: `src/threads/thrd_create.h`, `src/__support/common.h`, `src/__support/libc_errno.h`, `src/__support/macros/config.h`, `src/__support/threads/thread.h`.
- System/public includes: `threads.h`.

## Integration Points
- Compiled as an LLVM libc entrypoint object and linked behind the matching header declaration and public libc symbol.

## Risks
- Thread primitives are concurrency-sensitive; missed wakeups, invalid opaque-object layout, or timeout clock mismatches can produce rare deadlocks or wrong return codes.
- Any missed failure branch would leave `libc_errno` stale or return the wrong POSIX sentinel.
- Opaque public types are cast to internal types; the guarding layout assertions must remain accurate across target ABIs.

## Test/Build Signals
- Positive build signal: the source compiles as its CMake entrypoint object with all `hdr/types` and `src/__support` dependencies resolved.
- Runtime tests should cover success and failing syscall paths, asserting return sentinel values and `errno`/`libc_errno` mapping.
- Compile-time failures from `static_assert` are intentional signals of ABI layout drift.

## Source Facts
- Source length: 34 lines.
- File type: `.cpp` under `threads`.
- Research scope: this report is based only on the listed source file contents.
