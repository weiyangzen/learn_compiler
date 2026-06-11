# Research: sources/llvm-project/llvm/lib/Target/BPF/BTFDebug.h

Source group: `group-006495-89171e2e578e`
Grouped report: `Docs/researches/groups/group-006495-89171e2e578e_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/BTFDebug.h`
Purpose: declares the BTF type model and `BTFDebug` state machine used by the BPF backend. Important symbols/configuration: `BTFTypeBase` plus concrete subclasses for ints, enums, arrays, structs, funcs, vars, datasecs, tags, the `BTFStringTable`, and `BTFDebug` maps such as `DIToIdMap`, `FuncInfoTable`, `FieldRelocTable`, `PatchImms`, and `FixupDerivedTypes`. Integration role: defines ownership and cross-reference APIs (`addType`, `getTypeId`, `beginInstruction`, `endModule`) consumed by asm printing/lowering. Risks/study: state is highly mutation-heavy and completion-order-sensitive; study `visit*` entrypoints and the per-kind `completeType`/`emitType` contract first.
