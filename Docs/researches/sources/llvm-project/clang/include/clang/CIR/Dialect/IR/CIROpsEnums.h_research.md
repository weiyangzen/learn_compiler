# Research: sources/llvm-project/clang/include/clang/CIR/Dialect/IR/CIROpsEnums.h

Source group: `group-004799-2b9fe78073d2`
Grouped report: `Docs/researches/groups/group-004799-2b9fe78073d2_research.md`

## `sources/llvm-project/clang/include/clang/CIR/Dialect/IR/CIROpsEnums.h`
Purpose: wraps TableGen-generated CIR enum declarations with linkage-classification helpers and atomic-order validation. Important symbols: the `GlobalLinkageKind` predicates (`isExternalLinkage`, `isWeakForLinker`, `isInterposableLinkage`, etc.), deleted relational operators for `cir::MemOrder`, and `isValidCIRAtomicOrderingCABI`. Dependencies: generated `CIROpsEnums.h.inc`, MLIR builtin attrs, and LLVM’s `llvm_unreachable`. Integration role: shared semantic helpers for CIR global ops/interfaces and ABI-sensitive lowering. Risks/study notes: `isValidLinkage` currently excludes several enum cases that other helpers recognize (`available_externally`, `external_weak`, `common`, `appending`), so call-site intent matters; the deleted comparisons force explicit ordering logic for `MemOrder`.
