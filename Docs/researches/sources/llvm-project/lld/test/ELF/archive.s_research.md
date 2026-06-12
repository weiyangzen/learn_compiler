# Research: sources/llvm-project/lld/test/ELF/archive.s

## Purpose

`sources/llvm-project/lld/test/ELF/archive.s` is an LLVM lld ELF lit test for archive extraction and symbol resolution. It drives x86-64 ELF assembly or object fixtures through the linker and records the expected successful link-time lowering and output verification with FileCheck-style assertions.

Inline test notes emphasize: Nothing here. Just needed for the linker to create a undefined _start symbol; Test that the hitting the first object file after having a lazy symbol for.

## Important APIs and Data Structures

- Lit feature gates: `x86`.
- Command surface: `llvm-mc`, `llvm-ar`, `ld.lld`, `llvm-nm`, `FileCheck`.
- Symbol fixtures include `foo`, `bar` plus local labels used by the assembly body.
- FileCheck prefixes used for expected output include `CHECK`, `CHECK-NEXT`, `AR-FIRST`, `AR-FIRST-NEXT`.
- Topic-specific data includes `archive` markers, relocation modifiers, note bits, or output labels.

## Control Flow

It assembles the relevant fixture inputs with `llvm-mc` for the target triple and CPU/ABI options named by the RUN lines. Archive-oriented steps create regular or thin archives before invoking lld so member extraction can be observed. `ld.lld` then links executables, shared objects, relocatable outputs, or expected-failure invocations with the options under test. Inspection tools decode relocations, notes, symbol tables, sections, dynamic tags, hex dumps, or disassembly, and FileCheck binds those observations to stable expectations.

## Dependencies

- lit target feature `x86`
- fixture `Inputs/archive.s`
- fixture `Inputs/archive2.s`
- fixture `Inputs/archive3.s`
- fixture `Inputs/archive4.s`
- `llvm-mc`
- `llvm-ar`
- `ld.lld`
- `llvm-nm`
- `FileCheck`
- lld ELF driver

## Integration Points

- Archive symbol table scanning, lazy object extraction, and command-line grouping semantics in the ELF driver.
- LLVM lit regression infrastructure through FileCheck prefixes that encode externally visible behavior.

## Risks

- Archive tests are order-dependent and can regress if lazy extraction or missing-index policy changes.

## Test and Build Signals

- Runs only when lit reports `x86` support.
- Contains 15 RUN line(s); success requires every assembly/link/inspection pipeline to match its FileCheck expectations.
- `llvm-nm` checks symbol export/locality side effects.
