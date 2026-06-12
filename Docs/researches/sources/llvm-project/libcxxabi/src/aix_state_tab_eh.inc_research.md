# Research: sources/llvm-project/libcxxabi/src/aix_state_tab_eh.inc

## Purpose
Implements AIX state-table exception handling support for IBM legacy xlC and xlclang++ generated code.

## Important APIs/Data Structures
Defines FSM structures (`FSMEntry`, `FSM`, `StateVariable`), enums for action counts and flags, magic numbers for compiler variants, helper functions for destructor/delete invocation, address computation, state scanning, and exported functions such as `__xlcxx_personality_v0`, `__xlc_catch_matchv2`, `__xlc_throw_badexception`, `__xlc_exception_handle`, `__Deleted_Virtual`, and `__catchThrownException`.

## Control Flow
The personality routine validates unwind inputs, scans the state table during phase 1 for handlers, and during phase 2 performs cleanups or installs landing pads. Cleanup actions invoke destructors, delete functions, catch labels, cleanup labels, or terminate states. Helper routines bridge xlclang++ catch matching and exception handle retrieval.

## Dependencies
Depends on AIX traceback table structures from `<sys/debug.h>`, unwind APIs, libc++abi exception/layout helpers, vector cleanup, type matching, and C++ exception facilities.

## Integration Points
Included from the AIX personality implementation path and supports interoperability with AIX compiler-generated EH tables.

## Risks
This code decodes platform/compiler-specific binary metadata and stack slots, so layout drift is high risk. Debug tracing depends on `LIBCXXABI_PRINT_STATTAB`. Legacy xlC catch handlers are not interoperable and can cause fatal phase errors.

## Test/Build Signals
AIX EH tests and mixed xlclang++/libc++abi exception flows are the main validation signals. Errors surface as unwind fatal codes or `std::terminate`.
