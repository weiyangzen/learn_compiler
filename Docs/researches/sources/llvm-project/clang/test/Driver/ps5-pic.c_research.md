# Research: sources/llvm-project/clang/test/Driver/ps5-pic.c

Source group: `group-005818-abe4ab909814`
Grouped report: `Docs/researches/groups/group-005818-abe4ab909814_research.md`

## `sources/llvm-project/clang/test/Driver/ps5-pic.c`
- Purpose: validates PS5 compile-time PIC/PIE defaults and override handling in cc1 arguments.
- Important symbols/configuration: `CHECK-PIC2`, `CHECK-PIE2`, `CHECK-NO-PIC`, and diagnostic prefixes assert default PIC codegen, ignored `-fno-pic`/`-fno-pie`, and exceptions for `-mkernel`/`-mcmodel=kernel`.
- Dependencies: `FileCheck` against `-###` output only; no runtime code.
- Integration role: locks PS5’s “always PIC unless kernel-style trump card” rule at the driver/frontend handoff.
- Risks: sensitive to wording of user-facing diagnostics and to precedence rules between relocation model, code model, and PIC flags.
- Study note: unlike link-time PIE defaults in `ps5-linker.c`, this file is about cc1 relocation model selection.
