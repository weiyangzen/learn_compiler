# Research: sources/gcc/libstdc++-v3/include/bits/functexcept.h

## Purpose
`functexcept.h` centralizes internal helper declarations for throwing standard library exceptions. It lets libstdc++ code call small named helpers such as `__throw_bad_cast()` or `__throw_system_error(int)` instead of inlining throw statements everywhere, and it also supports builds configured with `-fno-exceptions`.

## Important APIs/Data Structures
- Throw helpers grouped by standard-library domain:
  `__throw_bad_exception`, `__throw_bad_cast`, `__throw_bad_typeid`, `__throw_range_error`, `__throw_ios_failure`, `__throw_system_error`, `__throw_future_error`, and `__throw_bad_function_call`.
- No classes or runtime data structures are defined here; this is a declaration-only support header.
- Attributes encode semantics: many helpers are `__noreturn__`, several are also `__cold__`.

## Control Flow
- There is no substantive runtime logic in this header itself. The control-flow contribution is indirection: callers jump to a dedicated helper that either throws the right exception object or aborts according to the library’s exception configuration.
- Overloaded `__throw_ios_failure` variants show how callers can pass either only a message or a message plus error code integer.
- Because the header only declares functions, the actual control transfer behavior lives in corresponding library source/object files.

## Dependencies
- Includes `<bits/c++config.h>` and `<bits/exception_defines.h>`.
- The declarations are only present when `_GLIBCXX_HOSTED` is true, reflecting hosted-library assumptions about the full exception ecosystem.

## Integration Points
- Used pervasively across libstdc++ internals to keep exception emission uniform and to avoid template bloat from repeated throw-site codegen.
- Connects directly to headers like `<functional>`, `<future>`, `<system_error>`, `<ios>`, and `<typeinfo>` by exposing domain-specific throw helpers for those subsystems.
- Relevant to `funcwrap`/call-wrapper code through `__throw_bad_function_call`.

## Risks
- Because this is an internal ABI surface, changing signatures would break many library object files.
- Hosted-only gating means freestanding or partially hosted configurations must not accidentally rely on these declarations.
- If helper implementations and standard exception types drift out of sync, failures become widespread because many subsystems centralize through these functions.

## Test/Build Signals
- Explicitly documented as support for `-fno-exceptions`, which is the key build-mode signal for this header.
- `__cold__` annotations indicate these paths are expected to be exceptional and may receive distinct code-generation treatment.
- The file is stable and declaration-oriented, so regression coverage should focus on linkage and correct exception type/message mapping rather than algorithmic behavior.
