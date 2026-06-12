# Research: sources/llvm-project/lldb/include/lldb/lldb-private.h

## Purpose
`lldb-private.h` is a private umbrella header that aggregates LLDB private enum, interface, type, and public declarations for internal consumers.

## Important APIs/Data Structures
The file defines no new APIs. It exposes the contents of `lldb-private-enumerations.h`, `lldb-private-interfaces.h`, `lldb-private-types.h`, and `lldb-public.h` through one include.

## Control Flow
There is no runtime control flow. It is only an include guard and four include directives.

## Dependencies
Its dependencies are exactly the four included LLDB headers. Through them, it indirectly depends on public LLDB definitions, smart pointer aliases, private callback signatures, LLVM helpers, and private enum contracts.

## Integration Points
Internal source files can include this umbrella when they need broad LLDB private surface area. It layers private declarations on top of the public umbrella.

## Risks
Umbrella headers can hide real dependencies and increase rebuild cost. Adding more includes here affects many internal translation units and can introduce include cycles.

## Test/Build Signals
The primary signal is full LLDB compilation. Include-cycle errors, unexpectedly large rebuilds, or ambiguous declarations after adding content to component headers can surface through this umbrella.
