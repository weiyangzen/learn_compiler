# Research: sources/llvm-project/lld/test/ELF/archive-no-index.s

## Purpose

`sources/llvm-project/lld/test/ELF/archive-no-index.s` is an LLVM lld ELF lit test for archive index diagnostics. It drives x86-64 ELF assembly or object fixtures through the linker and records the expected successful link-time lowering and output verification with FileCheck-style assertions.

Inline test notes emphasize: Tests error on archive file without a symbol table.

## Important APIs and Data Structures

- Lit feature gates: `x86`.
- Command surface: `llvm-mc`, `llvm-ar`, `ld.lld`, `count`, `FileCheck`.
- Symbol fixtures include `_start` plus local labels used by the assembly body.
- FileCheck prefixes used for expected output include `WARN`.
- Topic-specific data includes `archive` markers, relocation modifiers, note bits, or output labels.

## Control Flow

It assembles the relevant fixture inputs with `llvm-mc` for the target triple and CPU/ABI options named by the RUN lines. Archive-oriented steps create regular or thin archives before invoking lld so member extraction can be observed. `ld.lld` then links executables, shared objects, relocatable outputs, or expected-failure invocations with the options under test.

## Dependencies

- lit target feature `x86`
- fixture `Inputs/archive.s`
- `llvm-mc`
- `llvm-ar`
- `ld.lld`
- `count`
- `FileCheck`
- lld ELF driver

## Integration Points

- Archive symbol table scanning, lazy object extraction, and command-line grouping semantics in the ELF driver.
- LLVM lit regression infrastructure through FileCheck prefixes that encode externally visible behavior.

## Risks

- Archive tests are order-dependent and can regress if lazy extraction or missing-index policy changes.

## Test and Build Signals

- Runs only when lit reports `x86` support.
- Contains 8 RUN line(s); success requires every assembly/link/inspection pipeline to match its FileCheck expectations.
- Some checks use `count 0` to assert absence of notes, warnings, or output records.
