# Research: sources/llvm-project/lld/test/ELF/aarch64-memtag-globals.s

## Purpose

`sources/llvm-project/lld/test/ELF/aarch64-memtag-globals.s` is an LLVM lld ELF lit test for AArch64 memory-tagged global metadata emission. It drives AArch64 ELF assembly or object fixtures through the linker and records the expected successful link-time lowering and output verification with FileCheck-style assertions.

Inline test notes emphasize: # Functional testing for MTE globals; # Normally relocations are printed before the symbol tables, so reorder it a; # bit to make it easier on matching addresses of relocations up with the; # symbols.

## Important APIs and Data Structures

- Lit feature gates: `aarch64`.
- Command surface: `yaml2obj`, `ld.lld`, `not`, `FileCheck`, `split-file`, `llvm-mc`, `llvm-readelf`, `llvm-objdump`.
- Relocation names asserted or emitted in the test include `R_AARCH64_NONE`, `R_AARCH64_ABS64`, `R_AARCH64_RELATIVE`.
- FileCheck prefixes used for expected output include `CHECK-RELA`, `CHECK-SPECIAL-RELOCS`, `CHECK-DYNRELOC`, `CHECK-STATIC`, `CHECK-STATIC-NOT`, `CHECK-STATIC-NEXT`, `CHECK-STATIC-SPECIAL-RELOCS`, `CHECK-STATIC-SPECIAL-RELOCS-NEXT`, `CHECK`, `CHECK-DAG`.
- Topic-specific data includes `MTE`, `memtag`, `ABS64`, `RELATIVE`, `ABI` markers, relocation modifiers, note bits, or output labels.

## Control Flow

The test first expands embedded `#---` fixtures with `split-file`, creating separate object, linker-script, version-script, or shared-library inputs. Some fixtures are synthesized with `yaml2obj` to control ELF metadata that assembly alone cannot express compactly. It assembles the relevant fixture inputs with `llvm-mc` for the target triple and CPU/ABI options named by the RUN lines. `ld.lld` then links executables, shared objects, relocatable outputs, or expected-failure invocations with the options under test. Negative paths are wrapped in `not` and checked for exact diagnostics rather than producing a usable output file. Inspection tools decode relocations, notes, symbol tables, sections, dynamic tags, hex dumps, or disassembly, and FileCheck binds those observations to stable expectations.

## Dependencies

- lit target feature `aarch64`
- fixture `Inputs/aarch64-memtag-globals.s`
- `yaml2obj`
- `ld.lld`
- `not`
- `FileCheck`
- `split-file`
- `llvm-mc`
- `llvm-readelf`
- `llvm-objdump`
- lld ELF driver

## Integration Points

- AArch64 target backend relocation writer, thunk planner, PLT/GOT/TLS layout, and target-specific diagnostic code.
- LLVM lit regression infrastructure through FileCheck prefixes that encode externally visible behavior.
- Object-format readers expose sections, notes, symbols, relocations, dynamic tags, and program headers used as assertions.
- Disassembly checks connect linker decisions to concrete instruction encodings and target addresses.

## Risks

- Relocation addends, overflow checks, sign extension, and page/low-bit splitting are sensitive to address-layout changes.

## Test and Build Signals

- Runs only when lit reports `aarch64` support.
- Contains 21 RUN line(s); success requires every assembly/link/inspection pipeline to match its FileCheck expectations.
- Expected-failure invocations must fail for the checked reason and avoid extra unchecked diagnostics.
- Disassembly output is a build signal for exact instruction selection, thunk layout, and resolved branch targets.
- Readobj/readelf output is a build signal for section headers, symbol bindings, notes, dynamic tags, and relocation tables.
