# Research: sources/llvm-project/clang/lib/CodeGen/CGBlocks.h

Source group: `group-004872-8726e0d98dcd`
Grouped report: `Docs/researches/groups/group-004872-8726e0d98dcd_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CGBlocks.h`

**Purpose.** Declares the internal data model for block codegen: block/byref flag enums, capture classification, `BlockByrefInfo`, and `CGBlockInfo`, which carries the computed layout and capture map used throughout `CGBlocks.cpp`.

**Important symbols and configuration.**
- `BlockByrefFlags`, `BlockLiteralFlags`, `BlockFieldFlag_t`: encode ABI/runtime-visible bits for block literals and `__block` storage.
- `BlockFlags`, `BlockFieldFlags`: lightweight wrappers for bit operations; these centralize flag composition and equality checks.
- `BlockCaptureEntityKind`: canonical classification of how a capture must be copied/destroyed (`CXXRecord`, ARC strong/weak, pointer-auth, non-trivial C struct, runtime block object, or none).
- `BlockByrefInfo`: describes lowered `__block` storage shape (`Type`, captured field index/offset, alignment).
- `CGBlockInfo`: central block-lowering state, including global-vs-local eligibility, helper requirements, noescape/C++/stret/layout bits, LLVM struct type, block size/alignment, and a `DenseMap` from `VarDecl*` to capture metadata.
- `CGBlockInfo::Capture`: dual representation for either indexed captured storage or rematerialized constant capture, plus field type and copy/dispose metadata.

**Dependencies.**
- Pulls in `CodeGenFunction.h`, `CodeGenTypes.h`, `CGBuilder.h`, `CGCall.h`, `CGValue.h`, and AST types for `BlockDecl`, `BlockExpr`, `QualType`, `VarDecl`, `CharUnits`.
- The header is tightly coupled to `CGBlocks.cpp`; most fields are consumed there directly.

**Integration role.**
- Serves as the shared contract between block layout computation, block invoke emission, helper generation, and capture lookup.
- The `Capture` abstraction is especially important because later codegen can uniformly query either a constant capture or a struct field capture.

**Risks.**
- Bit values are part of ABI/runtime protocol; accidental renumbering would break emitted binaries.
- `Capture` stores either an index or a raw `llvm::Value*` in `uintptr_t`; this is compact but fragile and relies on internal invariants (`Data & 1` tagging).
- `CGBlockInfo` contains mutable/derived state (`UsesStret`, capture map pointers into `SortedCaptures`); container invalidation or reordering mistakes would be dangerous.

**Study notes.**
- Read this first to decode later control flow in `CGBlocks.cpp`.
- Focus on `CGBlockInfo::Capture::makeIndex` vs `makeConstant`; many later branches hinge on that distinction.
- The comments on block and byref flags are the quickest way to understand emitted runtime layout.
