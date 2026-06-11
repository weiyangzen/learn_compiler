# Research: sources/llvm-project/llvm/lib/Linker/CMakeLists.txt

Source group: `group-006355-e139db909a4f`
Grouped report: `Docs/researches/groups/group-006355-e139db909a4f_research.md`

## `sources/llvm-project/llvm/lib/Linker/CMakeLists.txt`
Purpose: defines the `LLVMLinker` component.

Important symbols/configuration:
- Sources are `IRMover.cpp` and `LinkModules.cpp`.
- `DEPENDS intrinsics_gen`.
- `LINK_COMPONENTS` include `Core`, `Object`, `Support`, `TransformUtils`, and `TargetParser`.

Dependencies:
- Requires generated intrinsics and core IR/object/link utilities.

Integration role:
- This is the build manifest for LLVM IR module linking infrastructure.

Risks:
- Nothing dynamic here; main relevance is the dependency boundary for the linker library.

Study notes:
- `TransformUtils` is required because `IRMover` relies on `ValueMapper`.
