# Research: sources/llvm-project/bolt/lib/Passes/StackPointerTracking.cpp

## Purpose
This file provides the concrete `StackPointerTracking` wrapper around `StackPointerTrackingBase`. It instantiates the generic stack-pointer data-flow analysis for normal use and defines formatted output for stack/frame offset pairs.

## Important APIs and Data Structures
The implemented API is the `StackPointerTracking` constructor, which forwards a `BinaryFunction` and allocator id to `StackPointerTrackingBase<StackPointerTracking>`. The file also overloads `operator<<` for `std::pair<int, int>`, printing the two tracked offset components.

## Control Flow
There is no custom transfer logic in this file. All control-flow and stack-state computation lives in the templated base class included through `StackPointerTracking.h`. Construction wires the concrete type into the CRTP base, and pair printing supports diagnostics or annotation rendering.

## Dependencies
The only direct dependency is `bolt/Passes/StackPointerTracking.h`. The implementation indirectly depends on whatever the base analysis requires: `BinaryFunction`, target instruction semantics, and MCPlusBuilder allocator identifiers.

## Integration Points
Other passes instantiate `StackPointerTracking` to query stack pointer and frame pointer offsets before or after instructions. In this work item, `StackAllocationAnalysis` consumes it directly, and `ValidateInternalCalls` defines a specialized sibling analysis using the same base template.

## Risks
This file is intentionally thin, so most correctness risk is in the base implementation. Constructor signature drift or ostream formatting mismatches would be the main local maintenance risks. The pair formatter assumes the pair components are printable integer offsets and does not label sentinel values.

## Test and Build Signals
Build signals are enough to validate this file locally: successful instantiation of the CRTP base and successful overload resolution for pair output. Behavioral tests should focus on users of `StackPointerTracking`, especially stack adjustment tracking, unknown states, and debug/annotation output that prints state pairs.
