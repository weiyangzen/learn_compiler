# Research: sources/llvm-project/lld/test/ELF/aarch64-patchinst.s

## Purpose

`sources/llvm-project/lld/test/ELF/aarch64-patchinst.s` is an LLVM lld ELF lit test for AArch64 patchable instruction relocation behavior. It drives AArch64 ELF assembly or object fixtures through the linker and records the expected successful link-time lowering and output verification with FileCheck-style assertions.

Inline test notes emphasize: # Deactivation symbol used without being defined: instruction emitted as usual; # Deactivation symbol defined: instructions overwritten with NOPs; # Relocation pointing to a non-SHN_UNDEF non-SHN_ABS symbol is an error; # Behavior unchanged by endianness: relocation always written as little endian.

## Important APIs and Data Structures

- Lit feature gates: `aarch64`.
- Command surface: `split-file`, `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `not`.
- Relocation names asserted or emitted in the test include `R_AARCH64_JUMP26`, `R_AARCH64_PATCHINST`.
- Symbol fixtures include `ds`, `ds0` plus local labels used by the assembly body.
- Section fixtures exercise `.text.f1`.
- `split-file` subfiles: `use.s`, `def.s`, `rel.s`.
- FileCheck prefixes used for expected output include `RELOC`, `UNDEF`, `DEF`, `ERROR`, `RELOC-NEXT`.
- Topic-specific data includes `JUMP26` markers, relocation modifiers, note bits, or output labels.

## Control Flow

The test first expands embedded `#---` fixtures with `split-file`, creating separate object, linker-script, version-script, or shared-library inputs. It assembles the relevant fixture inputs with `llvm-mc` for the target triple and CPU/ABI options named by the RUN lines. `ld.lld` then links executables, shared objects, relocatable outputs, or expected-failure invocations with the options under test. Negative paths are wrapped in `not` and checked for exact diagnostics rather than producing a usable output file. Inspection tools decode relocations, notes, symbol tables, sections, dynamic tags, hex dumps, or disassembly, and FileCheck binds those observations to stable expectations.

## Dependencies

- lit target feature `aarch64`
- `split-file`
- `llvm-mc`
- `ld.lld`
- `llvm-objdump`
- `FileCheck`
- `not`
- lld ELF driver

## Integration Points

- AArch64 target backend relocation writer, thunk planner, PLT/GOT/TLS layout, and target-specific diagnostic code.
- LLVM lit regression infrastructure through FileCheck prefixes that encode externally visible behavior.
- Disassembly checks connect linker decisions to concrete instruction encodings and target addresses.

## Risks

- Relocation addends, overflow checks, sign extension, and page/low-bit splitting are sensitive to address-layout changes.

## Test and Build Signals

- Runs only when lit reports `aarch64` support.
- Contains 35 RUN line(s); success requires every assembly/link/inspection pipeline to match its FileCheck expectations.
- Expected-failure invocations must fail for the checked reason and avoid extra unchecked diagnostics.
- Disassembly output is a build signal for exact instruction selection, thunk layout, and resolved branch targets.
