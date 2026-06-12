# Research: sources/llvm-project/lld/test/ELF/mips-elf-flags.s

## Purpose
`mips-elf-flags.s` is a lit regression test for MIPS ELF relocation, ABI, GOT, and dynamic linking behavior. The observable contract is encoded with FileCheck prefixes such as `SO`, `EXE`, `EXE-R2`, `EXE-R5`, `EXE-R6`, `OCTEON`.
It uses only the embedded LLVM IR or assembly plus `RUN:` commands to drive LLD ELF and compare the resulting diagnostics, symbols, sections, relocations, or generated LTO artifacts.
Source comments identify the intended scenario: Check generation of MIPS specific ELF header flags..

## Important APIs and Data Structures
- Primary exercised mechanisms: `section garbage collection`, `shared object output`, `ELF assembly directives`, `FileCheck pattern contract`.
- Test tools/APIs: `llvm-mc`, `ld.lld`, `FileCheck`.
- Notable symbols and labels: `__start`.
- Important assembler/directive data: `.text`.
- FileCheck namespaces: `SO`, `EXE`, `EXE-R2`, `EXE-R5`, `EXE-R6`, `OCTEON`, `MICRO`.

## Control Flow
- The lit flow has 23 logical `RUN:` command(s). It builds temporary bitcode/object inputs, invokes `ld.lld`, and inspects output with LLVM utilities or FileCheck.
- Command sample: `llvm-mc -filetype=obj -triple=mips-unknown-linux %S/Inputs/mips-dynamic.s -o %t-so.o`
- Command sample: `ld.lld %t-so.o --gc-sections -shared -o %t.so`
- Command sample: `llvm-readobj -h -A %t.so | FileCheck -check-prefix=SO %s`
- Command sample: `llvm-mc -filetype=obj -triple=mips-unknown-linux %s -o %t.o`
- Command sample: `ld.lld %t.o -o %t.exe`
- Additional commands cover alternate modes or negative cases; 18 command(s) are part of the same source-local test flow.
- Covered link/output modes include: `shared link`, `section GC`.

## Dependencies
- Lit constraints/directives: `REQUIRES: mips`.
- Target/triple coverage: `mips-unknown-linux`, `mips64-unknown-linux`.
- External test inputs referenced by this file: `Inputs/mips-dynamic.s`, `Inputs/mips-fpic.s`.
- Depends on the LLVM test toolchain named in `RUN:` lines, especially `llvm-mc`, `ld.lld`, `FileCheck`.
- The semantic dependency is LLD ELF behavior for the feature named by the file and encoded in its checks.

## Integration Points
- Integrated through LLVM lit: `%s`, `%t`, `%p`, and temporary files provide isolated per-test inputs and outputs.
- The test feeds LLD ELF either LLVM bitcode from `opt`/`llvm-as` or native objects from `llvm-mc`, then validates linker products with LLVM readers or disassemblers.
- For MIPS coverage, integration points include architecture-specific relocation classification, GOT layout, ABI flags, dynamic table tags, and readelf decoding.

## Risks
- Small changes in LLD symbol visibility, archive extraction, relocation scanning, layout, or LTO internalization can invalidate this test because expected names and section data are precise.
- FileCheck patterns are part of the contract; overly broad updates may miss regressions, while over-specific addresses/orderings can create brittle failures after legitimate layout changes.
- Target-specific tests depend on assembler, disassembler, relocation, and ABI conventions for the listed triples; cross-target default changes can affect outputs.

## Test and Build Signals
- Required lit gating is visible through: `REQUIRES: mips`.
- Build/test signal is successful execution of all 23 logical `RUN:` command(s) under lit, including all FileCheck validations.
- Expected output is verified by FileCheck prefixes: `SO`, `EXE`, `EXE-R2`, `EXE-R5`, `EXE-R6`, `OCTEON`, `MICRO`.
