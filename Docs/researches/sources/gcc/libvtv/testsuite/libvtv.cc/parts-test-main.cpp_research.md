# Research: sources/gcc/libvtv/testsuite/libvtv.cc/parts-test-main.cpp

## Purpose
This driver builds a small container of polymorphic parts and calls a virtual hook across the collection. It checks that VTV behaves when virtual targets are stored in a standard container and invoked from an iteration loop.

## Important APIs/Data Structures
- Important types are `MainParts`, `std::vector<ExtraParts*>`, and the derived `ExtraPartsViews` implementation.
- Key methods are `AddParts`, `PreEarlyInitialization`, and the virtual destructor that walks the vector in reverse order.

## Control Flow
`main` allocates `MainParts`, pushes one `ExtraPartsViews` instance into its vector, and calls `PreEarlyInitialization`, which loops over the vector and invokes the virtual method on each part.
When `MainParts` is later destroyed, it iterates in reverse order and deletes the stored polymorphic objects.

## Dependencies
It depends on STL `vector`, the `ExtraParts` class family, and compiler-generated VTV checks around the virtual call and delete sites.

## Integration Points
This file is the runtime center of the parts-test cluster formed with the three helper headers and sources.

## Risks
- The loop index uses `int` while `vector::size()` returns an unsigned type; that is harmless here but reflects the file's age.

## Test/Build Signals
The file carries `// { dg-do run }`, so the primary signal is successful compile and execution inside the `libvtv` testsuite with virtual-table verification instrumentation enabled.
