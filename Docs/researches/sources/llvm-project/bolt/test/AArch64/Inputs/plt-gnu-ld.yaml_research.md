# Research: sources/llvm-project/bolt/test/AArch64/Inputs/plt-gnu-ld.yaml

## Purpose

`plt-gnu-ld.yaml` captures a GNU ld style AArch64 executable layout with PLT/GOT/dynamic symbol metadata. The file is a `yaml2obj` source for a small AArch64 ELF image rather than hand-written assembly, which lets the test pin exact section headers, symbols, notes, dynamic records, and relocations.

## Important APIs/Data Structures

The fixture is structured around YAML ELF records:
- `FileHeader Machine: EM_AARCH64`
- `FileHeader Type: ET_EXEC`

Important sections, symbols, relocation/note markers include:
- `.interp`
- `.dynsym`
- `.dynstr`
- `.rela.dyn`
- `.rela.plt`
- `.plt`
- `.text`
- `.rodata`
- `.dynamic`
- `.got`
- `.got.plt`
- `.tm_clone_table`
- `__wrap_main`
- `_DYNAMIC`
- `_GLOBAL_OFFSET_TABLE_`
- `__bss_start__`
- `memcpy_p`
- `_bss_end__`
- `_edata`
- `__bss_end__`
- `memset_p`
- `__gmon_start__`
- `ET_EXEC`
- `PT_PHDR`
- `PT_INTERP`
- `PT_LOAD`
- `PT_DYNAMIC`
- `SHT_PROGBITS`
- `SHT_DYNSYM`
- `SHT_STRTAB`
- `SHT_RELA`
- `R_AARCH64_GLOB_DAT`

## Control Flow

The control flow is declarative: `yaml2obj` reads the `FileHeader`, emits `ProgramHeaders` where present, materializes the listed sections with the supplied bytes or relocation entries, and then installs the normal and dynamic symbol tables. BOLT or LLVM object tools consume the resulting ELF exactly as if it had been produced by an assembler/linker, so the test can focus on object-file edge cases that would be hard to reproduce reliably through normal compilation.

For this fixture, the relevant behavioral path is driven by the encoded section and symbol layout: executable bytes in text-like sections define the code BOLT disassembles, relocation records define what BOLT can symbolize or must preserve, and note/debug/dynamic records steer feature detection or debug-update behavior.

## Dependencies

The file depends on LLVM's YAML ELF schema, `yaml2obj`, AArch64 ELF constants, and BOLT readers for ELF headers, section flags, relocations, symbols, dynamic symbols, notes, and DWARF/debug sections where present. It also depends on exact byte contents staying aligned with the declared addresses and symbol values.

## Integration Points

This input integrates with adjacent lit tests by being converted into an ELF file, then passed to BOLT and inspection tools such as `llvm-readelf`, `llvm-objdump`, or `FileCheck`. It is especially useful for relocation, dynamic-linkage, property-note, and debug-section tests because it bypasses host linker variation.

## Risks

The fixture can become stale if LLVM's YAML schema names change or if BOLT's object reader starts requiring metadata omitted here. Because the bytes are opaque, a wrong address, size, addend, or symbol binding may silently turn the test into a different scenario. Large declarative fixtures also risk overfitting to one linker layout while missing behavior from real compiler output.

## Test/Build Signals

A healthy signal is that `yaml2obj` accepts the YAML and the consuming BOLT test observes the intended symbol, relocation, note, or debug behavior without parser errors. Additional signals are stable `llvm-readelf`/`llvm-objdump` output for the named sections and preserved AArch64 machine/type metadata.
