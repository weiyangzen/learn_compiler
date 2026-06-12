# Research: sources/llvm-project/bolt/test/X86/Inputs/blarge_new.yaml

## Purpose
- ELF YAML fixture used by BOLT tests to materialize a controlled object or executable image for blarge_new scenarios.
- In this subset it represents `X86 BOLT test input coverage` and should be read as a focused test/fixture rather than production BOLT implementation code.

## Important APIs/Data Structures
- Assembly labels/symbols: FileHeader, ProgramHeaders, Sections, Notes, Header, Dependencies, Entries, Relocations, Symbols, DynamicSymbols.
- Assembler directives include ....
- Section references include ...
- Relocation tokens present: R_X86_64_GLOB_DAT, R_X86_64_JUMP_SLOT, R_X86_64_REX_GOTPCRELX, R_X86_64_32, R_X86_64_PLT32, R_X86_64_PC32, R_X86_64_32S, R_X86_64_GOTPCRELX, R_X86_64_64.
- YAML top-level keys include FileHeader, ProgramHeaders, Sections, Symbols, DynamicSymbols.
- YAML named sections/symbol-like names include .interp, .note.gnu.build-id, GNU, .note.ABI-tag, .gnu.hash, .dynsym, .dynstr, .gnu.version, .gnu.version_r, GLIBC_2.2.5, GLIBC_2.29, GLIBC_2.4, .rela.dyn, .rela.plt, .init, .plt, .text, .fini.

## Control Flow
- There is no executable control flow in the YAML itself; yaml2obj-style consumers materialize the declared ELF header, sections, symbols, relocations, and dynamic metadata.

## Dependencies
- No direct external dependency is declared in this file; consumers inherit the BOLT lit environment.

## Integration Points
- Belongs to X86 BOLT test input coverage.
- Acts as a reusable input fixture for tests outside this file rather than a standalone lit test.
- Touches BOLT relocation handling paths and object-format printing/rewriting logic.

## Risks
- Relocation assertions are sensitive to linker relaxation, code model, PIE mode, and target-specific relocation naming.
- YAML fixtures are brittle to schema changes in llvm-yaml/ELF fields and to exact section or symbol offsets.

## Test/Build Signals
- Source size: 1648 lines, 62563 bytes.
- No local CHECK directives were found.
