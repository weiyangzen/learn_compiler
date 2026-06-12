# Research: sources/llvm-project/bolt/test/X86/Inputs/plt-mold.yaml

## Purpose
This YAML fixture models an ELF shared-object-style binary produced with mold-like PLT layout. It checks BOLT behavior on `ET_DYN` input with `.plt`, `.got`, `.got.plt`, dynamic symbols, and relocation metadata arranged differently from traditional executable fixtures.

## Important APIs/Data Structures
The document is `!ELF` with `ELFCLASS64`, `ET_DYN`, entry `0x13D0`, program headers, dynamic sections, and section symbols. Key sections are `.plt`, `.text`, `.rela.plt`, `.dynsym`, `.dynstr`, `.got`, `.got.plt`, `.dynamic`, `.eh_frame`, and `.eh_frame_hdr`. Important symbols include `printf$plt`, `main`, `_GLOBAL_OFFSET_TABLE_`, `_PROCEDURE_LINKAGE_TABLE_`, and dynamic symbol `printf`.

## Control Flow
Runtime control flow is represented by encoded bytes. The entry reaches executable text that calls or references `printf` through PLT machinery. BOLT control flow reconstruction must distinguish real `.text` functions from PLT stubs and avoid treating linker-generated PLT entries as ordinary optimizable code.

## Dependencies
The file depends on `yaml2obj`, ELF dynamic linking conventions, x86-64 relocation handling, and BOLT support for position-independent `ET_DYN` inputs. The modeled external dependency is `printf`.

## Integration Points
This input integrates with BOLT's parser for mold output, PLT symbol naming, dynamic relocation handling, and function discovery in PIE/shared-object address spaces. The explicit `printf$plt` symbol gives a named PLT entry for tests to match.

## Risks
Mold-specific section and symbol layout can expose assumptions tuned for GNU ld or lld. A wrong base-address interpretation for `ET_DYN` or a misclassified PLT symbol can corrupt calls or produce unstable diagnostics.

## Test/Build Signals
Signals are successful YAML conversion, BOLT accepting the `ET_DYN` binary, proper recognition of `printf$plt` as PLT code, and preserved dynamic relocation information in rewritten output.
