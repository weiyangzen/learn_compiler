# Research: sources/llvm-project/clang/test/OpenMP/declare_variant_implementation_vendor_codegen.cpp

Source group: `group-005848-8e1c4e85fa6e`
Grouped report: `Docs/researches/groups/group-005848-8e1c4e85fa6e_research.md`

## `sources/llvm-project/clang/test/OpenMP/declare_variant_implementation_vendor_codegen.cpp`
- Purpose: vendor-based variant codegen for `match(implementation={vendor(...)})`, including score precedence.
- Important symbols/config: same structural patterns as device-kind tests: base/variant globals, methods, static funcs, priority cases `prio_` and `prio1_`, linkage tests, and multi-vendor match `fn2`.
- Dependencies/integration: host-only/PCH codegen test; checks that `llvm` vendor matches cause variant bodies to be selected and non-selected bodies are not observed in returned constants.
- Risks/study notes: score precedence is explicit here; useful when reasoning about multiple vendor selectors on the same base function.
