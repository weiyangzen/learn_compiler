# Research: sources/llvm-project/llvm/include/llvm/TargetParser/CMakeLists.txt

Source group: `group-006241-73099d2061d8`
Grouped report: `Docs/researches/groups/group-006241-73099d2061d8_research.md`

## `sources/llvm-project/llvm/include/llvm/TargetParser/CMakeLists.txt`
- Purpose: build-system wiring for generating target parser include files from target `.td` definitions.
- Important symbols/configuration: `LLVM_TARGET_DEFINITIONS` is reassigned for ARM, AArch64, RISCV, and PowerPC; `tablegen(...)` emits `ARMTargetParserDef.inc`, `AArch64TargetParserDef.inc`, `RISCVTargetParserDef.inc`, and `PPCGenTargetFeatures.inc`; `add_public_tablegen_target(target_parser_gen)` groups them.
- Dependencies: depends on target TableGen sources under `lib/Target/*` and on matching custom generators (`-gen-arm-target-def`, `-gen-riscv-target-def`, `-gen-target-features`).
- Integration role: this is the source of generated parser data included by headers like `AArch64TargetParser.h`; parser correctness depends on these build steps running.
- Risks/study notes: the ARM and AArch64 generators both use `-gen-arm-target-def`, so understanding that backend is important when modifying shared schema. Generated files are build artifacts but included as if they were normal headers, so stale generation can cause confusing mismatches.
