# Research: sources/llvm-project/lld/test/ELF/aarch64-got-relocations-pauth.s

## Purpose

`sources/llvm-project/lld/test/ELF/aarch64-got-relocations-pauth.s` is an LLVM lld ELF lit test for AArch64 GOT relocations with pointer-authentication annotations. It drives AArch64 ELF assembly or object fixtures through the linker and records the expected successful link-time lowering and output verification with FileCheck-style assertions.

Inline test notes emphasize: # Symbol's values for bar and zed are equal since they contain no content (see Inputs/shared.s).

## Important APIs and Data Structures

- Lit feature gates: `aarch64`.
- Command surface: `split-file`, `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `llvm-objdump`, `not`.
- Relocation names asserted or emitted in the test include `R_AARCH64_AUTH_GLOB_DAT`, `R_AARCH64_AUTH_RELATIVE`.
- Symbol fixtures include `_start` plus local labels used by the assembly body.
- `split-file` subfiles: `ok.s`, `ok-tiny.s`, `err.s`.
- FileCheck prefixes used for expected output include `OK1`, `OK2`, `OK1-NEXT`, `OK2-NEXT`, `OK1-ASM`, `OK1-ASM-NEXT`, `OK2-ASM`, `OK2-ASM-NEXT`, `TINY1`, `TINY2`.
- Topic-specific data includes `PAuth`, `GOT`, `ADR`, `RELATIVE` markers, relocation modifiers, note bits, or output labels.

## Control Flow

The test first expands embedded `#---` fixtures with `split-file`, creating separate object, linker-script, version-script, or shared-library inputs. It assembles the relevant fixture inputs with `llvm-mc` for the target triple and CPU/ABI options named by the RUN lines. `ld.lld` then links executables, shared objects, relocatable outputs, or expected-failure invocations with the options under test. Negative paths are wrapped in `not` and checked for exact diagnostics rather than producing a usable output file. Inspection tools decode relocations, notes, symbol tables, sections, dynamic tags, hex dumps, or disassembly, and FileCheck binds those observations to stable expectations.

## Dependencies

- lit target feature `aarch64`
- fixture `Inputs/shared.s`
- `split-file`
- `llvm-mc`
- `ld.lld`
- `llvm-readelf`
- `FileCheck`
- `llvm-objdump`
- `not`
- lld ELF driver

## Integration Points

- AArch64 target backend relocation writer, thunk planner, PLT/GOT/TLS layout, and target-specific diagnostic code.
- LLVM lit regression infrastructure through FileCheck prefixes that encode externally visible behavior.
- Object-format readers expose sections, notes, symbols, relocations, dynamic tags, and program headers used as assertions.
- Disassembly checks connect linker decisions to concrete instruction encodings and target addresses.

## Risks

- Relocation addends, overflow checks, sign extension, and page/low-bit splitting are sensitive to address-layout changes.
- Security-property note merging must keep feature bits, warnings, and generated landing pads consistent across regular and shared inputs.

## Test and Build Signals

- Runs only when lit reports `aarch64` support.
- Contains 19 RUN line(s); success requires every assembly/link/inspection pipeline to match its FileCheck expectations.
- Expected-failure invocations must fail for the checked reason and avoid extra unchecked diagnostics.
- Disassembly output is a build signal for exact instruction selection, thunk layout, and resolved branch targets.
- Readobj/readelf output is a build signal for section headers, symbol bindings, notes, dynamic tags, and relocation tables.
