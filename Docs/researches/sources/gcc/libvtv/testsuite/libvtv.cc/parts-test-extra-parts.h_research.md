# Research: sources/gcc/libvtv/testsuite/libvtv.cc/parts-test-extra-parts.h

## Purpose
This header declares the polymorphic plugin-style base class used by the parts-test cluster.

## Important APIs/Data Structures
- `ExtraParts` exposes two virtual hooks, `PreEarlyInitialization` and `ToolkitInitialized`, plus an out-of-line virtual destructor.

## Control Flow
The header itself has no control flow; it defines the base contract that `MainParts` stores and that `ExtraPartsViews` overrides.

## Dependencies
It depends only on standard C++ class semantics.

## Integration Points
This file is the type-erased seam for the parts-test container in `parts-test-main.cpp`.

## Risks
- It is intentionally tiny, so the interesting behavior is distributed across the related `.cpp` files rather than visible here.

## Test/Build Signals
The file has no standalone driver. Its practical signal is successful compilation and linkage as a helper translation unit or header in the companion testcase.
