# Research: sources/llvm-project/lldb/source/API/SBTypeSynthetic.cpp

## Purpose

`SBTypeSynthetic.cpp` implements public scripted synthetic-child providers. These formatters define synthetic children for values by either referencing a Python class name or providing class code.

## Important APIs and Data Structures

- `SBTypeSynthetic` stores a `ScriptedSyntheticChildrenSP`.
- Factory APIs create providers with class names or script code.
- Kind/data APIs include `IsClassCode()`, `IsClassName()`, `GetData()`, `SetClassName()`, and `SetClassCode()`.
- Option and description APIs include `GetOptions()`, `SetOptions()`, and `GetDescription()`.
- Equality helpers distinguish shared implementation identity from semantic comparison.

## Control Flow

Factories reject null or empty data and create private scripted-synthetic implementations. Getters inspect whether the implementation stores class code or class name and return the relevant string through `ConstString`. Mutators use `CopyOnWrite_Impl()` before changing class data or options. Semantic equality compares implementation kind, options, and data.

## Dependencies

The file depends on `SBTypeSynthetic`, `SBStream`, `DataVisualization` scripted synthetic implementations, shared pointers, and instrumentation.

## Integration Points

Synthetic providers are registered in `SBTypeCategory` and consumed by LLDB value rendering to replace or augment displayed children. They are also tied to script-interpreter support when categories materialize providers.

## Risks

Scripted providers can fail later if class code or class names are invalid for the active interpreter. Copy-on-write correctness matters because providers may be shared between wrappers and registered categories. Pointer identity equality and semantic equality have different meanings.

## Test/Build Signals

Tests should cover class-name and class-code providers, data mutation, option mutation, semantic equality, copy-on-write behavior, category registration, and interpreter failure paths. Build signals include compatibility with `ScriptedSyntheticChildren` APIs.
