# Research: sources/llvm-project/libc/src/sys/select/select.h

## Purpose
This header declares the LLVM libc sys/select entrypoint interface for select, exposing the internal wrapper used by generated public headers and platform implementations.

## Important APIs/Data Structures
- Primary functions: `select` (declaration) returns `int` with parameters `int nfds, fd_set *__restrict read_set, fd_set *__restrict write_set, fd_set *__restrict error_set, struct timeval *__restrict timeout`.
- Data structures: structs `timeval`.

## Control Flow
- Include guards prevent duplicate definitions; includes establish required public types and support macros before declarations are visible.
- No runtime path is implemented here; callers compile against declarations and link to the platform object selected by CMake.
- Inline helper code executes in callers and therefore must preserve errno and ABI behavior without a separate object target.

## Dependencies
- Local LLVM libc/support includes: `src/__support/macros/config.h`.
- System/public includes: `sys/select.h`.

## Integration Points
- Included by the matching platform implementation and by generated libc entrypoint wiring; the declaration must stay synchronized with public headers and CMake target names.
- The function names here are the integration boundary between LLVM libc internal namespace entrypoints and externally visible libc symbols.

## Risks
- The main risk is declaration/implementation drift: the signature, namespace, and dependency list must remain consistent with the rest of LLVM libc.

## Test/Build Signals
- Positive build signal: the header is self-consistent under include-guard use and the matching implementation can include it without missing type definitions.
- Functional tests should exercise the declared libc entrypoint through public headers, verifying both success and documented failure cases.

## Source Facts
- Source length: 22 lines.
- File type: `.h` under `sys/select`.
- Research scope: this report is based only on the listed source file contents.
