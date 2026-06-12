# Research: sources/llvm-project/lld/test/ELF/aarch64-fpic-got.s

## Purpose

`sources/llvm-project/lld/test/ELF/aarch64-fpic-got.s` is an LLVM lld ELF lit test for AArch64 position-independent GOT access to shared objects. It drives AArch64 ELF assembly or object fixtures through the linker and records the expected successful link-time lowering and output verification with FileCheck-style assertions.

Inline test notes emphasize: # Checks if got access to dynamic objects is done through a got relative; # dynamic relocation and not using plt relative (R_AARCH64_JUMP_SLOT).

## Important APIs and Data Structures

- Lit feature gates: `aarch64`.
- Command surface: `split-file`, `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `llvm-objdump`.
- Relocation names asserted or emitted in the test include `R_AARCH64_JUMP_SLOT`, `R_AARCH64_GLOB_DAT`.
- Symbol fixtures include `_start` plus local labels used by the assembly body.
- `split-file` subfiles: `small.s`, `tiny.s`.
- FileCheck prefixes used for expected output include `RELOC`, `RELOC-NEXT`, `DIS-SMALL`, `DIS-SMALL-NEXT`, `DIS-TINY`, `DIS-TINY-NEXT`.
- Topic-specific data includes `GOT`, `PLT`, `ADR`, `RELATIVE` markers, relocation modifiers, note bits, or output labels.

## Control Flow

The test first expands embedded `#---` fixtures with `split-file`, creating separate object, linker-script, version-script, or shared-library inputs. It assembles the relevant fixture inputs with `llvm-mc` for the target triple and CPU/ABI options named by the RUN lines. `ld.lld` then links executables, shared objects, relocatable outputs, or expected-failure invocations with the options under test. Inspection tools decode relocations, notes, symbol tables, sections, dynamic tags, hex dumps, or disassembly, and FileCheck binds those observations to stable expectations.

## Dependencies

- lit target feature `aarch64`
- fixture `Inputs/shared.s`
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
- Contains 11 RUN line(s); success requires every assembly/link/inspection pipeline to match its FileCheck expectations.
- Disassembly output is a build signal for exact instruction selection, thunk layout, and resolved branch targets.
- Readobj/readelf output is a build signal for section headers, symbol bindings, notes, dynamic tags, and relocation tables.
