# Research: sources/llvm-project/clang/test/Driver/mips-gpopt-warning.c

Source group: `group-005813-3ac6d15fb631`
Grouped report: `Docs/researches/groups/group-005813-3ac6d15fb631_research.md`

## `sources/llvm-project/clang/test/Driver/mips-gpopt-warning.c`
- Purpose: checks diagnostics for `-mgpopt` when used with ABI calls on `mips-mti-elf`.
- Important symbols/configuration: two cases distinguish implicit `-mabicalls` from explicit `-mabicalls`; `IMPLICIT` and `EXPLICIT` prefixes verify different warning wording.
- Dependencies: Clang driver diagnostics only; no codegen or linking.
- Integration role: protects user-facing warning quality around mutually incompatible MIPS small-data/global-pointer optimization settings.
- Risks: only warning text is covered; behavior beyond “ignored with warning” is not checked.
- Study notes: this test documents that the driver tracks whether `-mabicalls` came from target defaults or from the command line.
