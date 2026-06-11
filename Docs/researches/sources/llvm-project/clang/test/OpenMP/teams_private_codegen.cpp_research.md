# Research: sources/llvm-project/clang/test/OpenMP/teams_private_codegen.cpp

Source group: `group-006016-eea58376ccb3`
Grouped report: `Docs/researches/groups/group-006016-eea58376ccb3_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_private_codegen.cpp`
- Purpose: codegen regression for `teams private(...)` with scalars, arrays, class types, references, bit-fields, aligned objects, constructors/destructors, and lambda bodies.
- Important symbols/config: templates `S<T>` and `SST<T>`, struct `SS` with bit-field and reference member, global aligned `volatile int g`, `main`, `tmain<int>()`; `CHECK1`/`CHECK3`/`CHECK9`/`CHECK11` split lambda vs non-lambda and 64-bit vs 32-bit ABIs.
- Dependencies/integration: validates offload argument marshaling, teams outlined functions, privatized stack allocation, array element constructor/destructor loops, lambda capture objects, and host fallback entrypoints for target regions inside constructors and templates.
- Risks/study notes: this is ABI-sensitive and object-lifetime-sensitive; noteworthy cases are private copies of references/bit-fields, preservation of alignment 128, ctor/dtor emission for privatized class arrays, and differences between lambda-captured private locals vs direct accesses.
