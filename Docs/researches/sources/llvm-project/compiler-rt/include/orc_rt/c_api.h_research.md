# Research: sources/llvm-project/compiler-rt/include/orc_rt/c_api.h

## Purpose
This header exposes the C ABI surface for the ORC runtime. It defines portable C/C++ linkage and strict-prototype macros, opaque types, executor-address wrappers, tagged union support, error handling hooks, runtime dynamic library operations, and lookup APIs.

## Important APIs/Data Structures
Important types include `orc_rt_Opaque`, `orc_rt_SessionRef`, `orc_rt_ExecutorAddress`, `orc_rt_CWrapperFunctionResult`, `orc_rt_CWrapperFunctionResultRelease`, `orc_rt_ErrorReporter`, `orc_rt_DylibHandle`, `orc_rt_LookupResult`, and `orc_rt_SymbolLookupSet`. API functions cover session creation/disposal, address conversion, wrapper result construction/release, error reporter setup, dynamic library open/search, symbol lookup set management, and lookup result access.

## Control Flow
The header itself has no implementation flow, but its API models ORC runtime usage: create or obtain a session, configure error reporting, open or reference a dynamic library handle, build a symbol lookup set, issue lookups, inspect lookup results, and release allocated wrapper results.

## Dependencies
It depends on standard C headers for integer and size types, plus compiler-specific pragma support for strict prototypes under Clang. It conditionally wraps declarations in `extern "C"` for C++.

## Integration Points
ORC runtime implementation files provide these symbols, and JIT clients or wrappers use the header as the stable C interface. `include/CMakeLists.txt` installs it when `COMPILER_RT_BUILD_ORC` is enabled.

## Risks
The API is ABI-facing, so type sizes, ownership rules, and release callbacks must remain stable. The strict-prototype pragmas are compiler-specific but guarded. Consumers must match allocation and release expectations for wrapper results and lookup data.

## Test/Build Signals
Signals include successful C and C++ compilation of ORC runtime users including this header, plus link-time resolution of `orc_rt_*` symbols when ORC runtime is built.
