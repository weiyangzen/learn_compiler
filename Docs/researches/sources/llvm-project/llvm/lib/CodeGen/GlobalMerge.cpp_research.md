# Research: sources/llvm-project/llvm/lib/CodeGen/GlobalMerge.cpp

Source group: `group-006282-5df95cda3cf8`
Grouped report: `Docs/researches/groups/group-006282-5df95cda3cf8_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/GlobalMerge.cpp`
- Purpose: module-level codegen pass that merges eligible `GlobalVariable`s into packed struct globals so multiple accesses can share one base address, reducing register pressure.
- Main symbols: `GlobalMergeImpl::run`, `doMerge(...)` overloads, `setMustKeepGlobalVariables`, `collectUsedGlobalVariables`, legacy `GlobalMerge` `FunctionPass`, and new-PM `GlobalMergePass::run`.
- Key configuration: hidden `cl::opt`s gate behavior, notably `enable-global-merge`, `global-merge-max-offset`, `global-merge-group-by-use`, `global-merge-all-const`, `global-merge-ignore-single-use`, `global-merge-on-const`, `global-merge-on-external`, and `global-merge-min-data-size`. `GlobalMergeOptions` is populated from these and module `SmallDataLimit`.
- Selection logic: skips declarations, TLS, implicit-section globals, preemptible globals, special `llvm.*`/metadata globals, tagged globals, globals with non-debug metadata, Mach-O sections with special splitting semantics, and anything recorded in `llvm.used`, `llvm.compiler.used`, landing pads, or `eh_typeid_for`.
- Grouping/dependencies: groups by `(address space, section, comdat)` via `MapVector`; separates mutable, BSS, and constant globals using `TargetLoweringObjectFile::getKindForGlobal`; use-based heuristic builds per-function `UsedGlobalSet`s with `StructuralHash`-like bitsets to avoid blindly merging unrelated globals.
- Merge implementation: creates a packed `StructType`, preserves preferred alignment and section/comdat from the first member, copies metadata with per-field offsets, rewrites uses to GEPs into the merged global, erases originals, and usually emits `GlobalAlias`es for original names.
- Integration role: target-sensitive IR/codegen canonicalization pass; Mach-O gets special linkage/alias handling to preserve debug behavior and work around linker issues.
- Risks: profitability heuristic is coarse because “used together” is approximated at function granularity; packed structs can change addressing costs; alias suppression on Mach-O for internal symbols changes symbol/debug surface; metadata preservation is intentionally conservative and may skip merge opportunities.
