# Research: sources/llvm-project/lld/test/ELF/aarch64-feature-pac.s

## Purpose

`sources/llvm-project/lld/test/ELF/aarch64-feature-pac.s` is an LLVM lld ELF lit test for AArch64 PAC feature note propagation. It drives AArch64 ELF assembly or object fixtures through the linker and records the expected successful link-time lowering and output verification with FileCheck-style assertions.

Inline test notes emphasize: # We do not add PAC support when the inputs don't have the .note.gnu.property; # PAC has no effect on PLT[0], for PLT[N]; # Turn on PAC entries with the -z pac-plt command line option. For files w/o; # GNU_PROPERTY_AARCH64_FEATURE_1_PAC set in GNU_PROPERTY_AARCH64_FEATURE_1_AND.

## Important APIs and Data Structures

- Lit feature gates: `aarch64`.
- Command surface: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `llvm-readelf`.
- Symbol fixtures include `_start`, `func1` plus local labels used by the assembly body.
- Section fixtures exercise `.note.gnu.property`.
- FileCheck prefixes used for expected output include `NOPAC`, `NOPAC-NEXT`, `SOGOTPLT`, `SOGOTPLT-NEXT`, `NOPACDYN-NOT`, `PACSO`, `PACSO-NEXT`, `SOGOTPLT2`, `SOGOTPLT2-NEXT`, `PACPROP`.
- Topic-specific data includes `BTI`, `PAC`, `PAuth`, `GOT`, `PLT`, `ADR` markers, relocation modifiers, note bits, or output labels.

## Control Flow

It assembles the relevant fixture inputs with `llvm-mc` for the target triple and CPU/ABI options named by the RUN lines. `ld.lld` then links executables, shared objects, relocatable outputs, or expected-failure invocations with the options under test. Inspection tools decode relocations, notes, symbol tables, sections, dynamic tags, hex dumps, or disassembly, and FileCheck binds those observations to stable expectations.

## Dependencies

- lit target feature `aarch64`
- fixture `Inputs/aarch64-pac1.s`
- fixture `Inputs/aarch64-func3.s`
- fixture `Inputs/aarch64-func3-pac.s`
- fixture `Inputs/aarch64-func2.s`
- `llvm-mc`
- `ld.lld`
- `llvm-objdump`
- `FileCheck`
- `llvm-readelf`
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
- Contains 22 RUN line(s); success requires every assembly/link/inspection pipeline to match its FileCheck expectations.
- Disassembly output is a build signal for exact instruction selection, thunk layout, and resolved branch targets.
- Readobj/readelf output is a build signal for section headers, symbol bindings, notes, dynamic tags, and relocation tables.
