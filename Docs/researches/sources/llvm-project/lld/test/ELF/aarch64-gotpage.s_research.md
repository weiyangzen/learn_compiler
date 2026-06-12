# Research: sources/llvm-project/lld/test/ELF/aarch64-gotpage.s

## Purpose

`sources/llvm-project/lld/test/ELF/aarch64-gotpage.s` is an LLVM lld ELF lit test for AArch64 GOT page relocation calculation. It drives AArch64 ELF assembly or object fixtures through the linker and records the expected successful link-time lowering and output verification with FileCheck-style assertions.

Inline test notes emphasize: # Check if the R_AARCH64_LD64_GOTPAGE_LO15 generates the GOT entries.

## Important APIs and Data Structures

- Lit feature gates: `aarch64`.
- Command surface: `split-file`, `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `llvm-objdump`.
- Relocation names asserted or emitted in the test include `R_AARCH64_LD64_GOTPAGE_LO15`, `R_AARCH64_GLOB_DAT`, `R_AARCH64_RELATIVE`.
- Symbol fixtures include `_start`, `global1`, `global2` plus local labels used by the assembly body.
- `split-file` subfiles: `script`, `test.s`.
- FileCheck prefixes used for expected output include `RELOCS-SHARED`, `RELOCS-PIE`, `DISAS`, `RELOCS-SHARED-NEXT`, `RELOCS-PIE-NEXT`, `DISAS-NEXT`.
- Topic-specific data includes `GOT`, `ADR`, `RELATIVE` markers, relocation modifiers, note bits, or output labels.

## Control Flow

The test first expands embedded `#---` fixtures with `split-file`, creating separate object, linker-script, version-script, or shared-library inputs. It assembles the relevant fixture inputs with `llvm-mc` for the target triple and CPU/ABI options named by the RUN lines. `ld.lld` then links executables, shared objects, relocatable outputs, or expected-failure invocations with the options under test. Inspection tools decode relocations, notes, symbol tables, sections, dynamic tags, hex dumps, or disassembly, and FileCheck binds those observations to stable expectations.

## Dependencies

- lit target feature `aarch64`
- `split-file`
- `llvm-mc`
- `ld.lld`
- `llvm-readobj`
- `FileCheck`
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
- Contains 7 RUN line(s); success requires every assembly/link/inspection pipeline to match its FileCheck expectations.
- Disassembly output is a build signal for exact instruction selection, thunk layout, and resolved branch targets.
- Readobj/readelf output is a build signal for section headers, symbol bindings, notes, dynamic tags, and relocation tables.
