# Research: sources/llvm-project/llvm/include/llvm/IR/Metadata.def

Source group: `group-006215-ed410e17fc55`
Grouped report: `Docs/researches/groups/group-006215-ed410e17fc55_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/Metadata.def`
- Purpose: X-macro registry of the metadata class hierarchy used to generate enums, forward declarations, `isa` support, typed aliases, and other boilerplate.
- Important symbols/configuration:
  - Requires one of the `HANDLE_METADATA*` macros to be defined by includers, otherwise errors out.
  - Provides layered defaults for generic metadata leaves/branches, MDNode leaves/branches, and specialized MDNode categories.
  - Enumerates base metadata kinds (`MDString`, `ValueAsMetadata`, `ConstantAsMetadata`, etc.) and the debug-info-heavy specialized subtree (`DILocation`, `DICompileUnit`, `DISubprogram`, etc.).
  - Ends by undefining all helper macros to avoid leakage.
- Dependencies: Pure preprocessor include fragment; consumed by headers like `Metadata.h` and `LLVMContext.h`.
- Integration role: Central taxonomy definition for metadata kind IDs and hierarchy-sensitive metaprogramming across LLVM IR.
- Risks:
  - Ordering and categorization are ABI/RTTI-sensitive because users generate enums and dispatch tables directly from this list.
  - Any addition/removal must be reflected consistently across all includers.
- Study notes: Read as infrastructure, not behavior. The exact class order determines `MetadataKind` enum values in `Metadata.h`.
