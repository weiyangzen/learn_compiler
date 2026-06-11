# Research: sources/llvm-project/clang/test/Driver/loongarch-msingle-float.c

Source group: `group-005812-93a5a337b132`
Grouped report: `Docs/researches/groups/group-005812-93a5a337b132_research.md`

## `sources/llvm-project/clang/test/Driver/loongarch-msingle-float.c`
Purpose: validates the `-msingle-float` preset, which implies `+f`, `-d`, `-lsx`, and ABI `lp64f`, with warnings on conflicting explicit `-mfpu`/`-mabi`. IR checks ensure the same state appears in `"target-features"`. Integration role: codifies preset behavior rather than raw feature toggling. Study note: disabling `lsx` is part of the preset contract here.
