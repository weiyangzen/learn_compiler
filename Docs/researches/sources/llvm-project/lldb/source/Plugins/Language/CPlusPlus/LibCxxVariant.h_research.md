# Research: sources/llvm-project/lldb/source/Plugins/Language/CPlusPlus/LibCxxVariant.h

## Purpose
Declares libc++ std::variant summary and synthetic frontend creation APIs.

## Important APIs/data structures
Exports LibcxxVariantSummaryProvider and LibcxxVariantFrontEndCreator with TypeSummaryImpl and CXXSyntheticChildren-compatible signatures.

## Control flow
No runtime flow; this header is the registration-facing contract implemented by LibCxxVariant.cpp.

## Dependencies
Includes TypeSynthetic, lldb-forward, Stream, TypeSummary, and ValueObject.

## Integration points
Allows the libc++ formatter category to bind variant type matchers to the summary provider and active-value synthetic frontend.

## Risks
Declaration drift from LibCxxVariant.cpp breaks linking. Keeping this API narrow is useful because variant layout details remain private to the implementation file.

## Test/build signals
Build signal is successful registration linkage. Runtime validation should indirectly cover both declared functions through libc++ std::variant display.
