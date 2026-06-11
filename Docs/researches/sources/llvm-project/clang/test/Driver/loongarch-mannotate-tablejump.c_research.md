# Research: sources/llvm-project/clang/test/Driver/loongarch-mannotate-tablejump.c

Source group: `group-005811-928a22654cff`
Grouped report: `Docs/researches/groups/group-005811-928a22654cff_research.md`

## `sources/llvm-project/clang/test/Driver/loongarch-mannotate-tablejump.c`
Purpose: verifies `-m[no-]annotate-tablejump` toggles the internal cc1 switch `-loongarch-annotate-tablejump`, with last-option-wins behavior. Integration role is flag lowering from user-facing option to backend/frontend internal knob. Study note: the test only observes cc1 emission, not generated code annotations.
