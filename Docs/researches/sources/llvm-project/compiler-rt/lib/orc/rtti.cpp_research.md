# Research: sources/llvm-project/compiler-rt/lib/orc/rtti.cpp

## Purpose

`rtti.cpp` provides the out-of-line anchor for the ORC runtime lightweight RTTI root. It ensures the root class has a key function and stable type identity support.

## Important APIs and Data Structures

The implemented API is `void RTTIRoot::anchor()` in namespace `orc_rt`.

## Control Flow

There is no runtime control flow beyond defining the empty anchor function. The presence of the definition supports vtable/key-function emission for `RTTIRoot` and types derived through `RTTIExtends`.

## Dependencies

The file depends only on `rtti.h`.

## Integration Points

`error.h` uses the RTTI hierarchy for typed error inspection. Any runtime type deriving from `RTTIExtends` relies on this common root definition.

## Risks

Removing the anchor can affect vtable emission and linkage for RTTI root types. The file must be linked into the runtime whenever code uses the custom RTTI classes out of line.

## Test and Build Signals

Build signals are successful linkage of code using `RTTIRoot`. Test signals include RTTI unit tests and typed error casting working without unresolved vtable/key-function symbols.
