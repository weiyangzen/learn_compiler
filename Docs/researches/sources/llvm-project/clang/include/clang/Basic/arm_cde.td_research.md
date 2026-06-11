# Research: sources/llvm-project/clang/include/clang/Basic/arm_cde.td

Source group: `group-004794-86250128c0b8`
Grouped report: `Docs/researches/groups/group-004794-86250128c0b8_research.md`

## `sources/llvm-project/clang/include/clang/Basic/arm_cde.td`
- Purpose: substantial TableGen schema for ACLE CDE intrinsics, including scalar, VFP, vector, masked, and macro-based wrappers.
- Important symbols/configuration: defines helper types like `f64`, `Float<t>`, `CDEIntrinsic`, immediate-range classes, `CDEIRInt`, `FunctionMacro`, coprocessor/immediate defs, multiclasses for `cx*`/`vcx*`, reinterpret helpers, and predicated forms.
- Dependencies/integration: includes `arm_mve_defs.td`; integrates frontend intrinsic signatures, LLVM IR intrinsic naming, header-only macro generation, polymorphic vector typing, and immediate validation into a single source schema.
- Risks/study notes: many wrappers rely on bitcasts, concatenated DAG fragments, and macro indirection to preserve ACLE surface syntax; mistakes here can produce mismatched header APIs versus IR lowering even if individual pieces compile.
