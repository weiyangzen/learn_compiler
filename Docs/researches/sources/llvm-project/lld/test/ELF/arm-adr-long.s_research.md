# Research: sources/llvm-project/lld/test/ELF/arm-adr-long.s

## Purpose

`sources/llvm-project/lld/test/ELF/arm-adr-long.s` is an LLVM lld ELF lit test for ARM ADR range extension behavior. It drives ARM ELF assembly or object fixtures through the linker and records the expected successful link-time lowering and output verification with FileCheck-style assertions.

Inline test notes emphasize: Test the long range encoding of R_ARM_ALU_PC_Gx sequences. We can encode an 8-bit.

## Important APIs and Data Structures

- Lit feature gates: `arm`.
- Command surface: `split-file`, `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.
- Relocation names asserted or emitted in the test include `R_ARM_ALU_PC_G0_NC`, `R_ARM_ALU_PC_G1`, `R_ARM_ALU_PC_G1_NC`, `R_ARM_ALU_PC_G2`, `R_ARM_LDR_PC_G2`, `R_ARM_LDR_PC_G1`, `R_ARM_LDRS_PC_G1`.
- Symbol fixtures include `_start` plus local labels used by the assembly body.
- Section fixtures exercise `.text.0`, `.text.1`, `.text.2`.
- `split-file` subfiles: `lds`, `asm`.
- FileCheck prefixes used for expected output include `CHECK`, `CHECK-NEXT`.
- Topic-specific data includes `ADR`, `ABI` markers, relocation modifiers, note bits, or output labels.

## Control Flow

The test first expands embedded `#---` fixtures with `split-file`, creating separate object, linker-script, version-script, or shared-library inputs. It assembles the relevant fixture inputs with `llvm-mc` for the target triple and CPU/ABI options named by the RUN lines. `ld.lld` then links executables, shared objects, relocatable outputs, or expected-failure invocations with the options under test. Inspection tools decode relocations, notes, symbol tables, sections, dynamic tags, hex dumps, or disassembly, and FileCheck binds those observations to stable expectations.

## Dependencies

- lit target feature `arm`
- `split-file`
- `llvm-mc`
- `ld.lld`
- `llvm-objdump`
- `FileCheck`
- lld ELF driver

## Integration Points

- ARM target backend branch relocation, interworking, attributes, mapping-symbol, and thunk-generation paths.
- LLVM lit regression infrastructure through FileCheck prefixes that encode externally visible behavior.
- Disassembly checks connect linker decisions to concrete instruction encodings and target addresses.

## Risks

- Relocation addends, overflow checks, sign extension, and page/low-bit splitting are sensitive to address-layout changes.

## Test and Build Signals

- Runs only when lit reports `arm` support.
- Contains 4 RUN line(s); success requires every assembly/link/inspection pipeline to match its FileCheck expectations.
- Disassembly output is a build signal for exact instruction selection, thunk layout, and resolved branch targets.
