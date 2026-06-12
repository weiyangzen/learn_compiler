# Research: sources/llvm-project/lld/test/ELF/ppc32-debug-names.s

## Purpose

`sources/llvm-project/lld/test/ELF/ppc32-debug-names.s` is an LLVM lld ELF lit regression test for DWARF .debug_names handling on PowerPC32 ELF. It assembles or links focused fixtures for target triples `powerpc` and verifies linked ELF output with FileCheck assertions. It also records expected diagnostics for invalid or boundary-case inputs.

## Important APIs and Data Structures

- Lit command surface: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `not`, `split-file`, `llvm-dwarfdump`.
- Lit constraints: `REQUIRES: ppc`.
- FileCheck prefixes: `NO_MERGE`, `READELF`, `DWARF`, `DWARF-NEXT`, `DEBUG_VALUE`.
- Assembly/linker data structures include sections `.debug_names`, `.text`, `.debug_abbrev`, `.debug_info`, `.debug_str_offsets`, `.debug_str`, `.note.GNU-stack`, `.debug_line` and directives `text`, `globl`, `p2align`, `type`, `Lfunc_begin0`, `cfi_startproc`, `cfi_def_cfa_offset`, `cfi_offset`, `cfi_def_cfa_register`, `Ltmp0`, `Ltmp1`, `Lfunc_end0`, `size`, `cfi_endproc`.
- Named symbol fixtures include `_Z2f12t1`, `main`.
- Linker options exercised include `-r`, `-N`.

## Control Flow

The file contains 8 RUN line(s), so control flow is encoded directly in lit shell pipelines rather than in reusable code. In order, the test splits embedded auxiliary inputs; assembles the in-file assembly into temporary object files; links them with `ld.lld` under the options being tested; inspects the result with `llvm-readelf`, `llvm-dwarfdump`; matches stable textual observations through FileCheck prefixes; uses `not` or checked stderr paths for expected failures.

## Dependencies

- `REQUIRES: ppc`
- `llvm-mc`
- `ld.lld`
- `llvm-readelf`
- `FileCheck`
- `not`
- `split-file`
- `llvm-dwarfdump`
- `lld ELF driver`
- `target triples `powerpc``

## Integration Points

- PowerPC ELF target writer behavior for branch stubs, TLS models, GOT/PLT relocations, copy relocations, and ifunc handling depending on the fixture.
- Section and segment assertions connect the linker layout algorithm to externally visible readobj/readelf/objdump output.
- Negative checks integrate command-line diagnostics with lit so failures remain part of the public compatibility contract.

## Risks

- The fixture is intentionally narrow: it protects the observed DWARF .debug_names handling contract but may not cover every ABI variant, relocation addend, or linker-script permutation near it.
- Readelf/readobj checks couple the test to section ordering, symbol ordering, dynamic tag formatting, and address layout decisions.
- Diagnostic tests must distinguish the intended error from earlier parser, assembler, or missing-tool failures.

## Test and Build Signals

- Lit only runs the test when constraints hold: `REQUIRES: ppc`.
- Passing requires all 8 RUN line(s) to complete with the expected exit status and all 113 checked output line(s) to match.
- Expected-failure commands must fail for the checked reason; an unexpected successful link or different diagnostic is a regression signal.
- Section, segment, symbol, note, GOT/PLT, or raw-byte dumps provide the externally visible evidence that lld laid out the output correctly.
