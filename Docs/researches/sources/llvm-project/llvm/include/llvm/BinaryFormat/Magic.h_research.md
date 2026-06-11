# Research: sources/llvm-project/llvm/include/llvm/BinaryFormat/Magic.h

Source group: `group-006166-c6251072b0b9`
Grouped report: `Docs/researches/groups/group-006166-c6251072b0b9_research.md`

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/Magic.h`
Purpose: format-identification API based on file magic bytes or file contents.

Important symbols/configuration: `file_magic::Impl` enum spanning LLVM IR, ELF, GOFF, Mach-O, COFF/PE, XCOFF, wasm, PDB, CUDA fatbinary, SPIR-V, offload formats, and others; `is_object()`, `identify_magic(StringRef)`, and `identify_magic(const Twine&, file_magic&)`.

Dependencies: `Compiler.h`, `<system_error>`, plus forward declarations for `StringRef` and `Twine`.

Integration role: common front door for lightweight file-type dispatch before full parsing.

Risks: `is_object()` currently returns true for anything not `unknown`, which is broader than “object file” in the narrow sense; callers must not overread that name.

Study notes: this header is intentionally small. The value is the centralized taxonomy, not implementation detail.
