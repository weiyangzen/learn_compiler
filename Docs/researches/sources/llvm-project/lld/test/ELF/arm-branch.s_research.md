# Research: sources/llvm-project/lld/test/ELF/arm-branch.s

## Purpose

`sources/llvm-project/lld/test/ELF/arm-branch.s` is an LLVM lld ELF lit test for ARM branch relocation behavior. It drives ARM ELF assembly or object fixtures through the linker and records the expected successful link-time lowering and output verification with FileCheck-style assertions.

Inline test notes emphasize: Test the Arm state R_ARM_CALL and R_ARM_JUMP24 relocation to Arm state destinations; R_ARM_CALL is used for branch and link (BL); R_ARM_JUMP24 is used for unconditional and conditional branches (B and B<cc>); Relocations defined in https://github.com/ARM-software/abi-aa/blob/main/aaelf32/aaelf32.rst.

## Important APIs and Data Structures

- Lit feature gates: `arm`.
- Command surface: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.
- Relocation names asserted or emitted in the test include `R_ARM_CALL`, `R_ARM_JUMP24`.
- Symbol fixtures include `callee_low`, `_start`, `callee_high` plus local labels used by the assembly body.
- Section fixtures exercise `.callee_low`, `.text`, `.callee_high`.
- FileCheck prefixes used for expected output include `CHECK`, `CHECK-NEXT`.
- Topic-specific data includes `ABI` markers, relocation modifiers, note bits, or output labels.

## Control Flow

It assembles the relevant fixture inputs with `llvm-mc` for the target triple and CPU/ABI options named by the RUN lines. `ld.lld` then links executables, shared objects, relocatable outputs, or expected-failure invocations with the options under test. Inspection tools decode relocations, notes, symbol tables, sections, dynamic tags, hex dumps, or disassembly, and FileCheck binds those observations to stable expectations.

## Dependencies

- lit target feature `arm`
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
- Contains 8 RUN line(s); success requires every assembly/link/inspection pipeline to match its FileCheck expectations.
- Disassembly output is a build signal for exact instruction selection, thunk layout, and resolved branch targets.
