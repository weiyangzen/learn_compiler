# Research: sources/llvm-project/llvm/lib/DWARFLinker/Parallel/SyntheticTypeNameBuilder.cpp

Source group: `group-006320-f05a437e33eb`
Grouped report: `Docs/researches/groups/group-006320-f05a437e33eb_research.md`

## `sources/llvm-project/llvm/lib/DWARFLinker/Parallel/SyntheticTypeNameBuilder.cpp`
Builds canonical synthetic names for ODR-deduplicated type DIEs, including parent scopes, signatures, template parameters, array dimensions, and fallback decl-file/line naming. Core routines are `assignName`, `addDIETypeName`, `addTypeName`, `addSignature`, `addReferencedODRDies`, `addParentName`, and the large `addTypePrefix` tag-to-prefix encoding; `OrderedChildrenIndexAssigner` computes stable per-kind child ordinals for order-sensitive anonymous children. Dependencies include `CompileUnit`, `TypePool`, DIE reference resolution, line-table filename lookup, and many DWARF attributes/tags. Integration role: these names are the deduplication key for parallel type merging; risks are recursion depth failures, malformed or cyclic references, naming instability when metadata differs across CUs, and deliberate `llvm_unreachable` on anonymous namespaces or unit tags. Study notes: separate “synthetic name used as pool key” from “human-readable-ish fragments”; the brace prefixes are structural disambiguators, not presentation strings.
