# Research: sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vmovn.c

Source group: `group-005745-1aa909b145ef`
Grouped report: `Docs/researches/groups/group-005745-1aa909b145ef_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vmovn.c`
- Purpose: Tests narrowing move intrinsics that merge widened vectors back into lower-width vectors, with special coverage for little-endian vs big-endian lowering.
- Important symbols/config: `vmovnbq_*`, `vmovntq_*`, masked `_m` forms. `LE` and `BE` check prefixes compare plain `bitcast` lowering on little-endian with `llvm.arm.mve.vreinterpretq.*` on big-endian.
- Dependencies: `<arm_mve.h>`, `+mve`, both `thumbv8.1m.main` and `thumbebv8.1m.main-arm` triples.
- Integration role: Confirms endian-aware vector reinterpretation plus lane interleaving, and checks predicated narrowing via `llvm.arm.mve.vmovn.predicated.*`.
- Risks: Endianness handling is the main sharp edge; this file exists to catch exactly that. Because BE and LE use different intermediate IR, refactors around bitcasts/reinterprets could regress only one side.
- Study notes: `nb` inserts into the bottom half, `nt` into the top half. Unpredicated forms are mostly expressed as shuffle/trunc logic; predicated forms route through dedicated intrinsics.
