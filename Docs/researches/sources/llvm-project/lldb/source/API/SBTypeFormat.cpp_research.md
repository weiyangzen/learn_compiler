# Research: sources/llvm-project/lldb/source/API/SBTypeFormat.cpp

## Purpose

`SBTypeFormat.cpp` implements public scalar and enum type formatters. These objects control how values of matching types are formatted, either with a built-in `lldb::Format` or an enum type name.

## Important APIs and Data Structures

- `SBTypeFormat` stores a `TypeFormatImplSP`.
- Constructors create either `TypeFormatImpl_Format` or `TypeFormatImpl_EnumType`.
- APIs include `GetFormat()`, `GetTypeName()`, `GetOptions()`, `SetFormat()`, `SetTypeName()`, `SetOptions()`, `GetDescription()`, and equality helpers.
- `CopyOnWrite_Impl()` clones or changes the underlying formatter kind before mutation.

## Control Flow

Getters validate the wrapper and inspect the formatter implementation kind before returning the relevant data. Setters request copy-on-write with the desired kind, then mutate the private implementation. If a setter changes from scalar format to enum type name or the reverse, copy-on-write creates the requested implementation type with existing options.

## Dependencies

The file depends on `SBTypeFormat`, `SBStream`, `DataVisualization` type-format implementations, `ConstString`, `lldb::Format`, shared pointers, and instrumentation.

## Integration Points

`SBTypeFormat` objects are registered through `SBTypeCategory` and are consumed by LLDB's data formatter lookup when rendering values. They provide the public API surface for users and scripts to configure display formats.

## Risks

The wrapper has two internal implementation kinds, so callers can receive invalid/default values if they ask for a scalar format from an enum formatter or vice versa. Copy-on-write must preserve options while avoiding mutation of shared registered instances. Pointer-identity equality differs from semantic `IsEqualTo()`.

## Test/Build Signals

Tests should cover scalar formatters, enum type-name formatters, option mutation, conversion between implementation kinds, descriptions, semantic equality, and category registration. Build signals include compatibility with `TypeFormatImpl` subclasses.
