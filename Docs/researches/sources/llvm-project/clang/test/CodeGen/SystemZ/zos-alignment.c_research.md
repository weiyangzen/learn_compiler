# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/zos-alignment.c

Source group: `group-005720-bd48c862d319`
Grouped report: `Docs/researches/groups/group-005720-bd48c862d319_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/zos-alignment.c`
- Purpose: z/OS layout and alignment regression test covering globals, bit-fields, zero-width bit-fields, `aligned`, `packed`, pragmas, flexible arrays, `__int128_t`, and unions.
- Important symbols/config: `DECL` checks global alignment differences between `static` and non-static aligned variables (`v0`/`v1`, `v2`/`v3`); `CHECK` uses `-fdump-record-layouts` for structs `s0`-`s12` and unions `u0`-`u3`.
- Dependencies/integration: exercises Clang record-layout code and z/OS-specific alignment policy, with outputs consumed from both LLVM IR and record-layout dumps.
- Risks/study notes: `v0`/`v2` being emitted with align 16 despite `aligned(32)` suggests target/linkage-specific capping for statics, while extern-visible versions retain 32. Zero-width bit-field handling and packed unions are the other subtle areas.
