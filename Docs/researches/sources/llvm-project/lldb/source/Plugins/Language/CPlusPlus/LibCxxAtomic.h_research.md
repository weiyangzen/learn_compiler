# Research: sources/llvm-project/lldb/source/Plugins/Language/CPlusPlus/LibCxxAtomic.h

## Purpose
Declares libc++ std::atomic formatter detection, value extraction, summary, and synthetic frontend creation APIs.

## Important APIs/data structures
Exports IsLibCxxAtomic, GetLibCxxAtomicValue, LibCxxAtomicSummaryProvider, and LibcxxAtomicSyntheticFrontEndCreator. These use ValueObject, Stream, TypeSummaryOptions, CXXSyntheticChildren, and SyntheticChildrenFrontEnd.

## Control flow
No executable flow; the header defines the formatter contract used by registration and implemented in LibCxxAtomic.cpp.

## Dependencies
Includes lldb-forward, Stream, TypeSummary, TypeSynthetic, and ValueObject.

## Integration points
Connects the libc++ formatter registry to the atomic implementation while allowing other files to reuse GetLibCxxAtomicValue if needed.

## Risks
Any mismatch between these declarations and implementation breaks plugin linkage. Detection semantics are intentionally layout-based, so callers should not assume every atomic-like type qualifies.

## Test/build signals
Build signal is successful inclusion and linkage. Runtime checks should confirm provider registration chooses the creator only for libc++ atomic layouts and exposes one Value child.
