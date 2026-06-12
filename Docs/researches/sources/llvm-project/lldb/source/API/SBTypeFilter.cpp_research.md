# Research: sources/llvm-project/lldb/source/API/SBTypeFilter.cpp

## Purpose

`SBTypeFilter.cpp` implements public synthetic-child filters for LLDB data formatters. A filter selects expression paths that should appear as children when displaying values of matching types.

## Important APIs and Data Structures

- `SBTypeFilter` stores a `TypeFilterImplSP`.
- Public APIs expose options, descriptions, clearing, expression-path count, indexed expression-path retrieval, replacement, and append.
- Assignment and `operator==` compare shared implementation identity.
- `IsEqualTo()` compares expression paths and options semantically.
- `CopyOnWrite_Impl()` protects shared filters before mutation.

## Control Flow

Constructors create an empty or option-bearing `TypeFilterImpl`. Mutating methods call `CopyOnWrite_Impl()`, which clones options and expression paths when the shared pointer has multiple owners. Path retrieval strips a leading dot before returning the public C string. Description output delegates to the private implementation.

## Dependencies

The file depends on `SBTypeFilter`, `SBStream`, `DataVisualization` filter implementations, string comparison, shared pointers, and instrumentation.

## Integration Points

`SBTypeFilter` instances are registered in `SBTypeCategory` and later used by value rendering to expose selected child expressions. They are one of the formatter variants accepted by LLDB's data visualization subsystem.

## Risks

Expression paths are strings interpreted later by value-object logic; invalid paths may register successfully but fail during display. Shared wrappers require copy-on-write correctness to avoid accidental mutation of registered filters. `operator!=` mirrors pointer identity and has different semantics from `IsEqualTo()`.

## Test/Build Signals

Tests should cover append, replace, clear, copy-on-write behavior, semantic equality, leading-dot stripping, and category registration. Build signals include compatibility with `TypeFilterImpl` path APIs.
