# Research: sources/llvm-project/lld/test/ELF/aarch64-feature-pauth.s

## Purpose

`sources/llvm-project/lld/test/ELF/aarch64-feature-pauth.s` is an LLVM lld ELF lit test for AArch64 pointer-authentication GNU property propagation. It drives AArch64 ELF assembly or object fixtures through the linker and records the expected successful link-time lowering and output verification with FileCheck-style assertions.

## Important APIs and Data Structures

- Lit feature gates: `aarch64`.
- Command surface: `split-file`, `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `not`, `llvm-objdump`.
- Symbol fixtures include `_start;` plus local labels used by the assembly body.
- Section fixtures exercise `.note.gnu.property`.
- `split-file` subfiles: `abi-tag-short.s`, `abi-tag-long.s`, `abi-tag-multiple.s`, `abi-tag1.s`, `abi-tag2.s`, `abi-tag-zero.s`, `no-info.s`.
- FileCheck prefixes used for expected output include `OK`, `ERR1`, `ERR1-NEXT`, `ERR2`, `ERR3`, `ERR4`, `ERR5`, `ERR5-NEXT`, `WARN1`, `WARN1-NEXT`.
- Topic-specific data includes `PAC`, `PAuth`, `GOT`, `PLT`, `ADR`, `ABI` markers, relocation modifiers, note bits, or output labels.

## Control Flow

The test first expands embedded `#---` fixtures with `split-file`, creating separate object, linker-script, version-script, or shared-library inputs. It assembles the relevant fixture inputs with `llvm-mc` for the target triple and CPU/ABI options named by the RUN lines. `ld.lld` then links executables, shared objects, relocatable outputs, or expected-failure invocations with the options under test. Negative paths are wrapped in `not` and checked for exact diagnostics rather than producing a usable output file. Inspection tools decode relocations, notes, symbol tables, sections, dynamic tags, hex dumps, or disassembly, and FileCheck binds those observations to stable expectations.

## Dependencies

- lit target feature `aarch64`
- fixture `Inputs/aarch64-func2.s`
- fixture `Inputs/aarch64-func3.s`
- `split-file`
- `llvm-mc`
- `ld.lld`
- `llvm-readelf`
- `FileCheck`
- `not`
- `llvm-objdump`
- lld ELF driver
- GNU property note parsing/merging

## Integration Points

- AArch64 target backend relocation writer, thunk planner, PLT/GOT/TLS layout, and target-specific diagnostic code.
- LLVM lit regression infrastructure through FileCheck prefixes that encode externally visible behavior.
- Object-format readers expose sections, notes, symbols, relocations, dynamic tags, and program headers used as assertions.
- Disassembly checks connect linker decisions to concrete instruction encodings and target addresses.

## Risks

- Security-property note merging must keep feature bits, warnings, and generated landing pads consistent across regular and shared inputs.

## Test and Build Signals

- Runs only when lit reports `aarch64` support.
- Contains 29 RUN line(s); success requires every assembly/link/inspection pipeline to match its FileCheck expectations.
- Expected-failure invocations must fail for the checked reason and avoid extra unchecked diagnostics.
- Disassembly output is a build signal for exact instruction selection, thunk layout, and resolved branch targets.
- Readobj/readelf output is a build signal for section headers, symbol bindings, notes, dynamic tags, and relocation tables.
