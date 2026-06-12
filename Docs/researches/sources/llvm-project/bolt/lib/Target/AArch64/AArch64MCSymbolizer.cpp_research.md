# Research: sources/llvm-project/bolt/lib/Target/AArch64/AArch64MCSymbolizer.cpp

## Purpose
This file implements AArch64 operand symbolization for BOLT. It attaches symbolic operands to decoded instructions by combining static relocation records, instruction semantics from `MCPlusBuilder`, and fallback PC-relative address resolution. It also contains AArch64-specific relocation repair for linker relaxation cases.

## Important APIs/Data Structures
`tryAddingSymbolicOperand()` is the main override. It receives an `MCInst`, raw decoded immediate value, instruction address, branch metadata, immediate offset/size, and instruction size. `adjustRelocation()` maps a `Relocation` and instruction pair to an adjusted relocation, or returns `std::nullopt` to ignore stale relocation data. `isPageAddressValidForGOT()` checks whether a page belongs to the `.got` section.

Important data structures include `BinaryFunction` for relocation lookup, `BinaryContext` for symbols and sections, `Relocation` for ELF relocation metadata, and `MCExpr`/`MCOperand` for symbolic operands.

## Control Flow
`tryAddingSymbolicOperand()` rejects branches and calls because the callee may pass unreliable branch flags and branch symbolization is handled elsewhere. It computes the instruction offset inside the owning function and looks for a relocation at that offset. If a relocation exists, `adjustRelocation()` decides whether to use, transform, or ignore it. Accepted relocations are converted into target-specific expressions through `BC.MIB->getTargetExprFor()` and appended as an operand.

If no usable relocation is present, the function only proceeds for instructions with PC-relative operands. It adds the instruction address to the decoded immediate to compute the target address. With `CreateNewSymbols` disabled, it only uses existing `BinaryData` symbols. With creation enabled, it delegates to `BC.handleAddressRef()` and then appends a symbolic operand with any target offset.

`adjustRelocation()` ignores stale low-12 relocations when ADRP+ADD or ADRP+LDR relaxed to ADR, ignores TLS relocations on MOVW instructions after linker TLS relaxation, rewrites GOT low-12 relocations on ADD instructions, and handles ADRP GOT-to-local relaxation by comparing symbol page values and `.got` membership. Remaining GOT references are redirected to a synthetic `__BOLT_got_zero` symbol with the relocation value as addend so later relaxation-fixup logic can inspect instruction pairs.

## Dependencies
The implementation depends on `AArch64MCSymbolizer.h`, `BinaryContext`, `BinaryFunction`, `MCPlusBuilder`, `Relocation`, LLVM `MCInst`, ELF relocation constants, and LLVM debug support. It relies heavily on target predicates supplied by `BC.MIB`, such as `isBranch()`, `isCall()`, `isADR()`, `isADRP()`, `isMOVW()`, and `isAddXri()`.

## Integration Points
The symbolizer is created by `AArch64MCPlusBuilder` and runs during BOLT disassembly. Its symbolic operands feed relocation preservation, address reference tracking, GOT relaxation repair, and later binary emission. The `__BOLT_got_zero` placeholder intentionally integrates with `FixRelaxationPass`, which resolves ambiguous GOT instruction pairs after both instructions are visible.

## Risks
The code must distinguish true GOT references from linker-relaxed local references with incomplete context. Misclassification can preserve stale relocations or lose required GOT semantics. TLS relaxation is handled by ignoring selected relocation types on MOVW, which is conservative but can hide unsupported symbol details. GOT page validation assumes a unique `.got` section and 4 KiB page alignment. Branch/call operands are deliberately skipped, so callers must provide separate branch symbolization paths.

## Test/Build Signals
Useful tests disassemble AArch64 binaries with ADR, ADRP+ADD, ADRP+LDR, GOT loads, GOT-to-local relaxed sequences, TLS-relaxed MOVW instructions, and PC-relative literals without relocations. Build signals include successful compilation with current BOLT relocation APIs and AArch64 ELF relocation constants. Debug output with `BOLT-DEBUG: ignoring relocation` indicates the ignored-relocation paths are being exercised.
