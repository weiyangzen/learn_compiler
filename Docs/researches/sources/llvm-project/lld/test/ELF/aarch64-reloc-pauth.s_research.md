# Research: sources/llvm-project/lld/test/ELF/aarch64-reloc-pauth.s

## Purpose

`sources/llvm-project/lld/test/ELF/aarch64-reloc-pauth.s` is an LLVM lld ELF lit test for AArch64 pointer-auth relocation lowering. It drives AArch64 ELF assembly or object fixtures through the linker and records the expected successful link-time lowering and output verification with FileCheck-style assertions.

Inline test notes emphasize: # Decoded SHT_RELR section is same as UNPACKED,; # but contains only the relative relocations; # Any relative relocations with odd offset or value wider than 32 bits stay in SHT_RELA; #                                       ^^^^^^^^ Implicit val = 0x30442 = 0x30440 + 2 = .test + 2.

## Important APIs and Data Structures

- Lit feature gates: `aarch64`.
- Command surface: `split-file`, `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `llvm-readelf`.
- Relocation names asserted or emitted in the test include `R_AARCH64_AUTH_RELATIVE`, `R_AARCH64_AUTH_ABS64`.
- Section fixtures exercise `.test`.
- `split-file` subfiles: `main.s`, `empty-relr.s`, `empty-rela.s`.
- FileCheck prefixes used for expected output include `UNPACKED`, `UNPACKED-NEXT`, `NOPIE`, `NOPIE-NEXT`, `RELR`, `HEX`, `RELR-NEXT`, `RELR-EMPTY`, `HEX-NEXT`, `EMPTY-RELR`.
- Topic-specific data includes `PAC`, `PAuth`, `ABS64`, `RELATIVE` markers, relocation modifiers, note bits, or output labels.

## Control Flow

The test first expands embedded `#---` fixtures with `split-file`, creating separate object, linker-script, version-script, or shared-library inputs. It assembles the relevant fixture inputs with `llvm-mc` for the target triple and CPU/ABI options named by the RUN lines. `ld.lld` then links executables, shared objects, relocatable outputs, or expected-failure invocations with the options under test. Inspection tools decode relocations, notes, symbol tables, sections, dynamic tags, hex dumps, or disassembly, and FileCheck binds those observations to stable expectations.

## Dependencies

- lit target feature `aarch64`
- fixture `Inputs/shared2.s`
- `split-file`
- `llvm-mc`
- `ld.lld`
- `llvm-readobj`
- `FileCheck`
- `llvm-readelf`
- lld ELF driver

## Integration Points

- AArch64 target backend relocation writer, thunk planner, PLT/GOT/TLS layout, and target-specific diagnostic code.
- LLVM lit regression infrastructure through FileCheck prefixes that encode externally visible behavior.
- Object-format readers expose sections, notes, symbols, relocations, dynamic tags, and program headers used as assertions.

## Risks

- Relocation addends, overflow checks, sign extension, and page/low-bit splitting are sensitive to address-layout changes.
- Security-property note merging must keep feature bits, warnings, and generated landing pads consistent across regular and shared inputs.

## Test and Build Signals

- Runs only when lit reports `aarch64` support.
- Contains 18 RUN line(s); success requires every assembly/link/inspection pipeline to match its FileCheck expectations.
- Readobj/readelf output is a build signal for section headers, symbol bindings, notes, dynamic tags, and relocation tables.
