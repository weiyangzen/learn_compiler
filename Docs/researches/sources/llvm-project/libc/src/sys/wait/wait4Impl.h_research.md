# Research: sources/llvm-project/libc/src/sys/wait/wait4Impl.h

## Purpose
This header declares the LLVM libc sys/wait entrypoint interface for Error, wait4impl, exposing the internal wrapper used by generated public headers and platform implementations.

## Important APIs/Data Structures
- Primary functions: `Error` (declaration) returns `return` with parameters `-pid`; `wait4impl` (inline/helper) returns `ErrorOr<pid_t>` with parameters `pid_t pid, int *wait_status, int options, struct rusage *usage`.
- Data structures: structs `rusage`.

## Control Flow
- Include guards prevent duplicate definitions; includes establish required public types and support macros before declarations are visible.
- No runtime path is implemented here; callers compile against declarations and link to the platform object selected by CMake.
- Inline helper code executes in callers and therefore must preserve errno and ABI behavior without a separate object target.

## Dependencies
- Local LLVM libc/support includes: `src/__support/OSUtil/syscall.h`, `src/__support/common.h`, `src/__support/error_or.h`, `src/__support/libc_errno.h`, `src/__support/macros/config.h`.
- System/public includes: `signal.h`, `sys/syscall.h`, `sys/wait.h`.

## Integration Points
- Included by the matching platform implementation and by generated libc entrypoint wiring; the declaration must stay synchronized with public headers and CMake target names.
- The function names here are the integration boundary between LLVM libc internal namespace entrypoints and externally visible libc symbols.

## Risks
- Any missed failure branch would leave `libc_errno` stale or return the wrong POSIX sentinel.

## Test/Build Signals
- Positive build signal: the header is self-consistent under include-guard use and the matching implementation can include it without missing type definitions.
- Functional tests should exercise the declared libc entrypoint through public headers, verifying both success and documented failure cases.

## Source Facts
- Source length: 88 lines.
- File type: `.h` under `sys/wait`.
- Research scope: this report is based only on the listed source file contents.
