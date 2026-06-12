# Research: sources/llvm-project/libc/src/threads/call_once.h

## Purpose
This header declares the LLVM libc threads entrypoint interface for call_once, exposing the internal wrapper used by generated public headers and platform implementations.

## Important APIs/Data Structures
- Primary functions: `call_once` (declaration) returns `void` with parameters `once_flag *flag, __call_once_func_t func`.

## Control Flow
- Include guards prevent duplicate definitions; includes establish required public types and support macros before declarations are visible.
- No runtime path is implemented here; callers compile against declarations and link to the platform object selected by CMake.
- Inline helper code executes in callers and therefore must preserve errno and ABI behavior without a separate object target.

## Dependencies
- Local LLVM libc/support includes: `src/__support/macros/config.h`.
- System/public includes: `threads.h`.

## Integration Points
- Included by the matching platform implementation and by generated libc entrypoint wiring; the declaration must stay synchronized with public headers and CMake target names.
- The function names here are the integration boundary between LLVM libc internal namespace entrypoints and externally visible libc symbols.

## Risks
- Thread primitives are concurrency-sensitive; missed wakeups, invalid opaque-object layout, or timeout clock mismatches can produce rare deadlocks or wrong return codes.

## Test/Build Signals
- Positive build signal: the header is self-consistent under include-guard use and the matching implementation can include it without missing type definitions.
- Functional tests should exercise the declared libc entrypoint through public headers, verifying both success and documented failure cases.

## Source Facts
- Source length: 21 lines.
- File type: `.h` under `threads`.
- Research scope: this report is based only on the listed source file contents.
