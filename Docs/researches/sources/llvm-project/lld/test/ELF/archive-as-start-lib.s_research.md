# Research: sources/llvm-project/lld/test/ELF/archive-as-start-lib.s

## Purpose

`sources/llvm-project/lld/test/ELF/archive-as-start-lib.s` is an LLVM lld ELF lit test for archive handling for --start-lib semantics. It drives x86-64 ELF assembly or object fixtures through the linker and records the expected successful link-time lowering and output verification with FileCheck-style assertions.

Inline test notes emphasize: # Create an archive with incomplete index: foo is missing; # The incomplete archive index is ignored. -u foo extracts weird.a(b.o); # In GNU ld, foo is undefined.

## Important APIs and Data Structures

- Lit feature gates: `x86`.
- Command surface: `split-file`, `llvm-mc`, `llvm-ar`, `llvm-nm`, `FileCheck`, `ld.lld`, `not`.
- Symbol fixtures include `_start`, `foo` plus local labels used by the assembly body.
- `split-file` subfiles: `a.s`, `b.s`.
- FileCheck prefixes used for expected output include `UNSUPPORTED`, `ARMAP`, `ARMAP-NEXT`, `ARMAP-EMPTY`, `CHECK`.
- Topic-specific data includes `archive` markers, relocation modifiers, note bits, or output labels.

## Control Flow

The test first expands embedded `#---` fixtures with `split-file`, creating separate object, linker-script, version-script, or shared-library inputs. It assembles the relevant fixture inputs with `llvm-mc` for the target triple and CPU/ABI options named by the RUN lines. Archive-oriented steps create regular or thin archives before invoking lld so member extraction can be observed. `ld.lld` then links executables, shared objects, relocatable outputs, or expected-failure invocations with the options under test. Inspection tools decode relocations, notes, symbol tables, sections, dynamic tags, hex dumps, or disassembly, and FileCheck binds those observations to stable expectations.

## Dependencies

- lit target feature `x86`
- `split-file`
- `llvm-mc`
- `llvm-ar`
- `llvm-nm`
- `FileCheck`
- `ld.lld`
- `not`
- lld ELF driver

## Integration Points

- Archive symbol table scanning, lazy object extraction, and command-line grouping semantics in the ELF driver.
- LLVM lit regression infrastructure through FileCheck prefixes that encode externally visible behavior.

## Risks

- Archive tests are order-dependent and can regress if lazy extraction or missing-index policy changes.

## Test and Build Signals

- Runs only when lit reports `x86` support.
- Contains 9 RUN line(s); success requires every assembly/link/inspection pipeline to match its FileCheck expectations.
- `llvm-nm` checks symbol export/locality side effects.
