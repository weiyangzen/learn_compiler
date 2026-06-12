# Research: sources/llvm-project/bolt/lib/Rewrite/RSeqRewriter.cpp

## Purpose

`RSeqRewriter.cpp` protects restartable sequence critical sections from unsafe optimization. It detects relocations in the `__rseq_cs` section, maps those references back to containing `BinaryFunction` objects, and marks affected functions ignored so BOLT does not rewrite code that restartable sequence metadata expects to remain stable.

## Important APIs and Data Structures

- `RSeqRewriter final : MetadataRewriter` implements `preCFGInitializer()`.
- `BC.allocatableSections()` is scanned for the special `__rseq_cs` section.
- `BinarySection::dynamicRelocations()` and `BinarySection::relocations()` provide the references to restartable sequence descriptors.
- `BC.getFunctionForSymbol()` resolves symbol-based relocations.
- `BC.getBinaryFunctionContainingAddress()` resolves relative relocations using relocation addends.
- `BinaryFunction::setIgnored()` disables optimization for a matched function.
- `createRSeqRewriter(BinaryContext &BC)` constructs the rewriter with name `rseq-cs-rewriter`.

## Control Flow

During the pre-CFG phase, the rewriter scans allocatable sections and ignores all sections except `__rseq_cs`. For each dynamic and static relocation in that section, a shared `handleRelocation` lambda tries to identify the referenced function. Symbol relocations are resolved through the relocation symbol; relative relocations are resolved through the addend address.

If no function is found, the rewriter emits a warning naming whether the relocation was dynamic. If a function is found and not already ignored, it emits an informational message and marks the function ignored. The phase then returns success.

## Dependencies

The rewriter depends on BOLT core function and section abstractions plus the metadata rewriter interface. It also depends on relocation classification through `Relocation::isRelative()` and on `llvm/Support/Errc.h` only for the broader error support included by the file.

## Integration Points

`RSeqRewriter` plugs into the `MetadataManager` pre-CFG phase. It must run before CFG construction and optimization decisions, because it changes `BinaryFunction` eligibility by setting the ignored flag. The output affects later disassembly, CFG construction, optimization passes, and emission through normal `BinaryFunction` state.

## Risks

The implementation only recognizes the section name `__rseq_cs`; binaries using a different convention would not be protected by this pass. If a relocation cannot be resolved to a function, the rewriter warns but continues, which may leave an unsafe function optimizable. The code assumes symbol and relative relocation addends are sufficient to find the containing function and does not inspect restartable sequence record contents directly.

## Test and Build Signals

Useful tests should include binaries with `__rseq_cs` static relocations, dynamic relocations, symbol-based references, and relative references. Runtime signals include `BOLT-INFO` messages for functions that become ignored and `BOLT-WARNING` messages for unresolved entries. A successful build confirms integration with `MetadataRewriter`, `BinarySection`, `Relocation`, and `BinaryFunction` APIs.
