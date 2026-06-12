# Research: sources/llvm-project/lldb/tools/lldb-dap/DAPForward.h

## Purpose
Provides forward declarations for lldb-dap and LLDB SB types to reduce include coupling.

## Important APIs/data structures
Declares lldb-dap classes such as `DAP`, request/response handlers, breakpoint types, `Log`, `Watchpoint`, and protocol `var_ref_t`; also declares many LLDB SB API classes and `llvm::json::Object`.

## Control flow
No runtime control flow. The file is a dependency-management layer.

## Dependencies
It intentionally has minimal dependencies and only opens namespaces for declarations.

## Integration points
Included by headers that need pointer/reference declarations without pulling in full LLDB or DAP definitions.

## Risks
Forward declarations must match real declarations. Incorrect class/struct namespace declarations can cause ODR or compile failures once full definitions are included.

## Test/build signals
The primary signal is successful compilation under include-what-you-use pressure. Header hygiene tests or IWYU checks would catch unnecessary full includes.
