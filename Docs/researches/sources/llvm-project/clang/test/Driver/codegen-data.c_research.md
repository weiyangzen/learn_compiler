# Research: sources/llvm-project/clang/test/Driver/codegen-data.c

Source group: `group-005807-45a488f6b128`
Grouped report: `Docs/researches/groups/group-005807-45a488f6b128_research.md`

## `sources/llvm-project/clang/test/Driver/codegen-data.c`
- Purpose: verifies `-fcodegen-data-generate` and `-fcodegen-data-use[=file]` lower correctly and conflict properly.
- Important config: checks `-mllvm -codegen-data-generate`, `-codegen-data-use-path=default.cgdata`, linker `-plugin-opt=` forms for ELF LTO, `-mllvm` forwarding for Darwin LTO, and special `lld` Mach-O `--codegen-data-generate-path`.
- Integration role: driver-to-LLVM/linker bridge for codegen-data collection/consumption.
- Risks/study notes: platform split is the key detail here: ELF uses plugin opts, Darwin mostly uses `-mllvm`, and LLD Mach-O has its own linker flag.
