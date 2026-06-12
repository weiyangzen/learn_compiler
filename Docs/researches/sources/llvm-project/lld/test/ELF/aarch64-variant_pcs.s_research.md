# Research: sources/llvm-project/lld/test/ELF/aarch64-variant_pcs.s

## Purpose

`sources/llvm-project/lld/test/ELF/aarch64-variant_pcs.s` is an LLVM lld ELF lit test for AArch64 variant PCS symbol and PLT behavior. It drives AArch64 ELF assembly or object fixtures through the linker and records the expected successful link-time lowering and output verification with FileCheck-style assertions.

Inline test notes emphasize: # An object with a variant_pcs symbol but without a R_AARCH64_JMP_SLOT; # An object with a variant_pcs symbol and with a R_AARCH64_JMP_SLOT; # An object with a variant_pcs symbol and with a R_AARCH64_IRELATIVE; # Check if STO_AARCH64_VARIANT_PCS is kept on symbol st_other for both undef,.

## Important APIs and Data Structures

- Lit feature gates: `aarch64`.
- Command surface: `split-file`, `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`.
- Relocation names asserted or emitted in the test include `R_AARCH64_JMP_SLOT`, `R_AARCH64_IRELATIVE`.
- Symbol fixtures include `func_global_def`, `ifunc_global_def`, `func_global_hidden`, `ifunc_global_hidden`, `ifunc_local` plus local labels used by the assembly body.
- `split-file` subfiles: `1.s`, `2.s`, `3.s`, `4.s`, `5.s`.
- FileCheck prefixes used for expected output include `CHECK1`, `CHECK2`, `CHECK3`, `CHECK4`, `CHECK4-NOT`, `CHECK5`, `CHECK5-NEXT`.
- Topic-specific data includes `IFUNC`, `IRELATIVE`, `RELATIVE`, `variant PCS` markers, relocation modifiers, note bits, or output labels.

## Control Flow

The test first expands embedded `#---` fixtures with `split-file`, creating separate object, linker-script, version-script, or shared-library inputs. It assembles the relevant fixture inputs with `llvm-mc` for the target triple and CPU/ABI options named by the RUN lines. `ld.lld` then links executables, shared objects, relocatable outputs, or expected-failure invocations with the options under test. Inspection tools decode relocations, notes, symbol tables, sections, dynamic tags, hex dumps, or disassembly, and FileCheck binds those observations to stable expectations.

## Dependencies

- lit target feature `aarch64`
- `split-file`
- `llvm-mc`
- `ld.lld`
- `llvm-readelf`
- `FileCheck`
- lld ELF driver

## Integration Points

- AArch64 target backend relocation writer, thunk planner, PLT/GOT/TLS layout, and target-specific diagnostic code.
- LLVM lit regression infrastructure through FileCheck prefixes that encode externally visible behavior.
- Object-format readers expose sections, notes, symbols, relocations, dynamic tags, and program headers used as assertions.

## Risks

- Relocation addends, overflow checks, sign extension, and page/low-bit splitting are sensitive to address-layout changes.
- IFUNCs require special PLT/IPLT and dynamic relocation handling; incorrect symbol visibility can change relocation type or resolver address.

## Test and Build Signals

- Runs only when lit reports `aarch64` support.
- Contains 16 RUN line(s); success requires every assembly/link/inspection pipeline to match its FileCheck expectations.
- Readobj/readelf output is a build signal for section headers, symbol bindings, notes, dynamic tags, and relocation tables.
