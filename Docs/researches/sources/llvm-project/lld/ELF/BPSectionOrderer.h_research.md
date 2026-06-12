# Research: sources/llvm-project/lld/ELF/BPSectionOrderer.h

## Purpose

This header declares the ELF entry point for Balanced Partitioning section ordering. It documents that the pass orders function and data sections to improve startup time and compressed size, especially when inputs use one-function/data-per-section compiler options.

## Important APIs/data structures

The public API is:

`llvm::DenseMap<const InputSectionBase *, int> runBalancedPartitioning(Ctx &, llvm::StringRef profilePath, llvm::ArrayRef<BPCompressionSortSpec> compressionSortSpecs, bool forFunctionCompression, bool forDataCompression, bool compressionSortStartupFunctions, bool verbose);`

The function accepts the linker context, a profile path, compression sort specs, booleans controlling whether function and data compression ordering are enabled, whether startup functions participate in compression sorting, and verbosity.

It forward-declares `Ctx` and `InputSectionBase` to keep the header light and includes the common balanced-partitioning type `BPCompressionSortSpec`.

## Control flow

The header itself contains no implementation logic. Control enters through `runBalancedPartitioning`, whose definition in `BPSectionOrderer.cpp` collects candidate sections and delegates to the common balanced-partitioning algorithm.

## Dependencies

The header depends on `lld/Common/BPSectionOrdererBase.h` for `BPCompressionSortSpec`, and on LLVM `ArrayRef`, `DenseMap`, and `StringRef`. It intentionally avoids including ELF section and context definitions beyond forward declarations.

## Integration points

ELF writer or driver code can include this header to request a section order map. The returned `DenseMap<const InputSectionBase *, int>` fits the same ordering contract used by other profile-guided ordering mechanisms in the ELF linker.

## Risks

The API exposes several booleans whose combinations affect ordering semantics. Call sites need to pass consistent option-derived values or they can request a mixed startup/compression policy unintentionally. The header’s documentation explicitly relies on section granularity; without function/data sections, the algorithm has less useful freedom.

## Test/build signals

Header build coverage comes through `BPSectionOrderer.cpp` and any caller that invokes balanced partitioning. Functional tests should validate option parsing to this API, behavior with and without function/data sections, and stable `DenseMap` order values for known profiles.
