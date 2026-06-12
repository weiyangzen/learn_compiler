# Research: sources/llvm-project/lldb/source/Plugins/MemoryHistory/asan/CMakeLists.txt

## Purpose
This file builds the AddressSanitizer-backed LLDB memory-history plugin.

## Important APIs/data structures
It defines `lldbPluginMemoryHistoryASan` with `add_lldb_library(... PLUGIN)`, compiling `MemoryHistoryASan.cpp`.

## Control flow
CMake processes this target after the parent directory sets `LLDB_PLUGIN_KIND` to `MemoryHistory`. The target is linked with LLDB core, expression, target, value-object, and process utility libraries.

## Dependencies
The link list includes `lldbCore`, `lldbExpression`, `lldbTarget`, `lldbValueObject`, and `lldbPluginProcessUtility`, matching the implementation's use of plugin registration, expression evaluation, process/thread APIs, value-object traversal, and `HistoryThread`.

## Integration points
The target contributes the `asan` memory-history provider registered by `MemoryHistoryASan::Initialize`.

## Risks
Missing `lldbExpression` or `lldbValueObject` would break expression evaluation or result parsing at link time. Missing `lldbPluginProcessUtility` would affect synthetic history-thread support.

## Test/build signals
The immediate build signal is successful creation of `lldbPluginMemoryHistoryASan`. Functional tests need an ASan-instrumented inferior exposing `__asan_get_alloc_stack`.
