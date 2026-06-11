# Research: sources/llvm-project/clang/test/OpenMP/declare_target_codegen.cpp

Source group: `group-005847-492f56704025`
Grouped report: `Docs/researches/groups/group-005847-492f56704025_research.md`

## `sources/llvm-project/clang/test/OpenMP/declare_target_codegen.cpp`
- Purpose: host/device IR codegen test for `declare target` and `link`, including globals, lambdas, templates, virtual functions, target regions, device-type filtering, address-space globals, and PCH reload on device.
- Important symbols/config: globals `dx/dy/bbb/ccc/ddd/eee/fff/ggg/hhh`, `out_decl_target`, template `TemplateClass`, struct `S`, functions `foo/bar/baz2/baz5`, virtual hierarchies `B`, `C`, `TTT`, `Bake`, device-type-gated `host_fun/device_fun`, address-space(3) `PAIR pair`.
- Dependencies: OpenMP host/device compilation split, offload entries, protected visibility, weak refs (`__t_create`), virtual emission rules, target kernel generation.
- Integration role: broad integration test for which declarations materialize on host vs device and how offloading regions reference declare-target entities.
- Risks/study notes: mixes symbol-presence checks with negative emission checks; especially useful for studying how virtual/member/template entities become device-visible only when needed.
