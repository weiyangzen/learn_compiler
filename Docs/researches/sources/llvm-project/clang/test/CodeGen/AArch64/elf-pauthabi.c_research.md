# Research: sources/llvm-project/clang/test/CodeGen/AArch64/elf-pauthabi.c

Source group: `group-005103-af361b4d6523`
Grouped report: `Docs/researches/groups/group-005103-af361b4d6523_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/elf-pauthabi.c`
Purpose: checks module metadata emitted for the AArch64 ELF pointer-authentication ABI under different `-fptrauth-*` options.
Important symbols/configuration: many RUN lines, each enabling a different subset of ptrauth options; a single `foo()` is enough to force module emission. Checks focus on `!"aarch64-elf-pauthabi-platform"` and `!"aarch64-elf-pauthabi-version"` metadata entries.
Dependencies/integration role: validates that Clang encodes feature selections into the ABI version bitfield and keeps the platform constant.
Risks/study notes: this file is metadata-only; it does not validate function lowering. It is best read as a flag-to-version-map reference for the ELF pauth ABI surface.
