# Research: sources/llvm-project/clang/lib/AST/RecordLayoutBuilder.cpp

Source group: `group-004837-a595f9c8af20`
Grouped report: `Docs/researches/groups/group-004837-a595f9c8af20_research.md`

## `sources/llvm-project/clang/lib/AST/RecordLayoutBuilder.cpp`
- Purpose: core record-layout engine for Clang AST. It computes `ASTRecordLayout` for C structs/unions, C++ classes, and Objective-C interfaces, including field offsets, base offsets, size/alignment, virtual base placement, and layout diagnostics.
- Important symbols:
  - `BaseSubobjectInfo`: graph node for direct/indirect base subobjects, including shared virtual-base bookkeeping.
  - `ExternalLayout`: overlay for layouts supplied by an external AST source; can override field/base offsets and size/alignment.
  - `EmptySubobjectMap`: enforces empty-base / `no_unique_address` aliasing rules by tracking empty subobjects at offsets.
  - `ItaniumRecordLayoutBuilder`: Itanium/AIX/PS-family layout path, with detailed handling for primary bases, bitfields, packing, AIX preferred alignment, and external layout inference.
  - `MicrosoftRecordLayoutBuilder`: MS ABI layout path, including `vfptr`/`vbptr` injection, `vtordisp`, MS bitfield rules, and required-alignment propagation.
  - `ASTContext::getASTRecordLayout`, `getObjCLayout`, `getCurrentKeyFunction`, `DumpRecordLayout`: public integration points.
- Configuration and dependencies:
  - Heavy dependence on `ASTContext`, `TargetInfo`, `RecordLayout`, `Decl/CXX/ObjC` AST nodes, and ABI knobs from `LangOptions`.
  - Layout behavior is steered by attributes and flags visible here: `PackedAttr`, `AlignMac68kAttr`, `AlignNaturalAttr`, `MaxFieldAlignmentAttr`, `NoUniqueAddressAttr`, `PackStruct`, `ClangABICompat`, `DumpRecordLayouts`, MS `vtordisp` mode, CUDA visibility filtering, and target predicates like AIX / Darwin / PS / Windows GNU / MSVC.
- Integration role:
  - This is the authoritative source of AST-level layout metadata that later consumers use for semantic checks, codegen, debug info interop, `offsetof`-style queries, vtable/key-function decisions, and layout dumps/tests.
  - The final `ASTRecordLayout` objects are cached in `ASTContext::ASTRecordLayouts` / `ObjCLayouts`.
- Risks:
  - Very high ABI fragility: many target- and version-specific branches can silently change offsets or size.
  - Empty-subobject and tail-padding reuse rules are subtle; bugs here would surface as ABI breaks or miscompiled `[[no_unique_address]]` / EBO cases.
  - External layout inference can downgrade alignment based on observed offsets; mismatched external data could mask layout issues.
  - Bitfield logic is especially branch-heavy across System V, AIX, and MS rules.
- Study notes:
  - Start at `ASTContext::getASTRecordLayout` to see dispatch and object construction.
  - Then follow `InitializeLayout` → `LayoutNonVirtualBases` / `LayoutFields` / `LayoutVirtualBases` → `FinishLayout`.
  - Read `EmptySubobjectMap` separately; it explains most overlap-prevention behavior.
