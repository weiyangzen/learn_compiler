# Research: sources/llvm-project/lld/test/ELF/aarch64-tlsdesc-pauth.s

## Purpose

`sources/llvm-project/lld/test/ELF/aarch64-tlsdesc-pauth.s` is an LLVM lld ELF lit test for AArch64 TLSDESC relocations with pointer authentication. It drives AArch64 ELF assembly or object fixtures through the linker and records the expected successful link-time lowering and output verification with FileCheck-style assertions.

Inline test notes emphasize: Create relocation against local TLS symbols where linker should; create target specific dynamic TLSDESC relocation where addend is; the symbol VMA in tls block; R_AARCH64_AUTH_TLSDESC - 0x0 -> start of tls block.

## Important APIs and Data Structures

- Lit feature gates: `aarch64`.
- Command surface: `split-file`, `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `llvm-readobj`, `not`.
- Relocation names asserted or emitted in the test include `R_AARCH64_AUTH_TLSDESC`.
- Symbol fixtures include `a`, `local1`, `local2` plus local labels used by the assembly body.
- Section fixtures exercise `.tbss`.
- `split-file` subfiles: `a.s`, `ok.s`, `err1.s`, `err2.s`, `err3.s`.
- FileCheck prefixes used for expected output include `REL`, `CHECK`, `CHECK-NEXT`, `REL-NEXT`, `ERR1`, `ERR2`, `ERR3`.
- Topic-specific data includes `PAuth`, `TLSDESC`, `TLS`, `GOT`, `ADR` markers, relocation modifiers, note bits, or output labels.

## Control Flow

The test first expands embedded `#---` fixtures with `split-file`, creating separate object, linker-script, version-script, or shared-library inputs. It assembles the relevant fixture inputs with `llvm-mc` for the target triple and CPU/ABI options named by the RUN lines. `ld.lld` then links executables, shared objects, relocatable outputs, or expected-failure invocations with the options under test. Negative paths are wrapped in `not` and checked for exact diagnostics rather than producing a usable output file. Inspection tools decode relocations, notes, symbol tables, sections, dynamic tags, hex dumps, or disassembly, and FileCheck binds those observations to stable expectations.

## Dependencies

- lit target feature `aarch64`
- `split-file`
- `llvm-mc`
- `ld.lld`
- `llvm-objdump`
- `FileCheck`
- `llvm-readobj`
- `not`
- lld ELF driver
- ELF TLS layout and relaxation logic

## Integration Points

- AArch64 target backend relocation writer, thunk planner, PLT/GOT/TLS layout, and target-specific diagnostic code.
- LLVM lit regression infrastructure through FileCheck prefixes that encode externally visible behavior.
- Object-format readers expose sections, notes, symbols, relocations, dynamic tags, and program headers used as assertions.
- Disassembly checks connect linker decisions to concrete instruction encodings and target addresses.

## Risks

- Relocation addends, overflow checks, sign extension, and page/low-bit splitting are sensitive to address-layout changes.
- Security-property note merging must keep feature bits, warnings, and generated landing pads consistent across regular and shared inputs.
- TLS models couple code relaxation with GOT/TLSDESC entries, dynamic relocations, and TLS block alignment.

## Test and Build Signals

- Runs only when lit reports `aarch64` support.
- Contains 20 RUN line(s); success requires every assembly/link/inspection pipeline to match its FileCheck expectations.
- Expected-failure invocations must fail for the checked reason and avoid extra unchecked diagnostics.
- Disassembly output is a build signal for exact instruction selection, thunk layout, and resolved branch targets.
- Readobj/readelf output is a build signal for section headers, symbol bindings, notes, dynamic tags, and relocation tables.
