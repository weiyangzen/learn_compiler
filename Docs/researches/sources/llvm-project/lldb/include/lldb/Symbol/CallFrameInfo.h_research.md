# Research: sources/llvm-project/lldb/include/lldb/Symbol/CallFrameInfo.h

## Purpose
Defines the abstract interface for call-frame information providers that can produce unwind plans.

## Important APIs/Data Structures
`CallFrameInfo` declares pure virtual `GetAddressRange`, `GetUnwindPlan(ranges, addr)`, and `GetUnwindPlan(addr)` plus a virtual destructor.

## Control Flow
Concrete providers, such as DWARF CFI readers, implement range lookup and plan construction. Unwind clients ask for the address range and then obtain a plan for the current frame address.

## Dependencies
Depends on `Address.h` and forward-declared address range/unwind-plan types through included declarations.

## Integration Points
Used as a common abstraction for object-file debug frame and exception frame unwind data.

## Risks
Implementations must agree on address spaces and section-relative versus load addresses. Returning null plans versus empty plans must be handled consistently by unwind selection code.

## Test/Build Signals
Build signals come from LLDB symbol/unwind modules compiling against these declarations. Runtime signals include symbol lookup, source lookup, stack unwinding, variable resolution, line table queries, and debug-info parser tests.
