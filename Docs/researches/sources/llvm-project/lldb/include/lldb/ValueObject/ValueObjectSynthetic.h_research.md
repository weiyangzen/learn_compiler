# Research: sources/llvm-project/lldb/include/lldb/ValueObject/ValueObjectSynthetic.h

## Purpose
Declares a `ValueObject` wrapper whose children are produced by synthetic child providers or filters instead of direct debug-info layout.

## Important APIs/Data Structures
`ValueObjectSynthetic` holds a `SyntheticChildrenSP`, `SyntheticChildrenFrontEnd`, child caches by index/name, a synthetic children vector, child count, parent type name, and lazy flags for child/value availability.

## Control Flow
When a synthetic provider applies, the wrapper creates or refreshes a front end, asks it for child count and children, caches results under `m_child_mutex`, and delegates static/dynamic/value behavior to the parent as appropriate.

## Dependencies
Depends on `CompilerType`, `ConstString`, `ValueObject`, LLDB definitions/enums/forward/private enums, `SyntheticChildrenFrontEnd`, mutex, maps, vector, and optional.

## Integration Points
Used by LLDB's data formatters, Python synthetic providers, filters, and user-facing variable display.

## Risks
Provider lifetimes are protected by holding `m_synth_sp`, but frontend behavior may still be external/scripted. Cache invalidation, mutex coverage, and name-to-index mapping must stay correct across stops.

## Test/Build Signals
Tests should cover Python/native synthetic providers, child count caching, child lookup by name/index, provider deletion while values live, and invalid execution context updates.
