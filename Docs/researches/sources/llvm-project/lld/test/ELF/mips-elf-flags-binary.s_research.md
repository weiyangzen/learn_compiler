# Research: sources/llvm-project/lld/test/ELF/mips-elf-flags-binary.s

## Purpose
`mips-elf-flags-binary.s` is a lit regression test for MIPS ELF relocation, ABI, GOT, and dynamic linking behavior. The observable contract is encoded with FileCheck prefixes such as `O32`, `N32`, `N64`.
It uses only the embedded LLVM IR or assembly plus `RUN:` commands to drive LLD ELF and compare the resulting diagnostics, symbols, sections, relocations, or generated LTO artifacts.
Source comments identify the intended scenario: Check deducing MIPS specific ELF header flags from `emulation`..

## Important APIs and Data Structures
- Primary exercised mechanisms: `FileCheck pattern contract`.
- Test tools/APIs: `echo`, `ld.lld`, `FileCheck`.
- FileCheck namespaces: `O32`, `N32`, `N64`.

## Control Flow
- The lit flow has 9 logical `RUN:` command(s). It builds temporary bitcode/object inputs, invokes `ld.lld`, and inspects output with LLVM utilities or FileCheck.
- Command sample: `echo -n "BLOB" > %t.binary`
- Command sample: `ld.lld -m elf32btsmip -r -b binary %t.binary -o %t.out`
- Command sample: `llvm-readobj -h %t.out | FileCheck -check-prefix=O32 %s`
- Command sample: `echo -n "BLOB" > %t.binary`
- Command sample: `ld.lld -m elf32btsmipn32 -r -b binary %t.binary -o %t.out`
- Additional commands cover alternate modes or negative cases; 4 command(s) are part of the same source-local test flow.
- Covered link/output modes include: `relocatable link`.

## Dependencies
- Lit constraints/directives: `REQUIRES: mips`.
- Depends on the LLVM test toolchain named in `RUN:` lines, especially `echo`, `ld.lld`, `FileCheck`.
- The semantic dependency is LLD ELF behavior for the feature named by the file and encoded in its checks.

## Integration Points
- Integrated through LLVM lit: `%s`, `%t`, `%p`, and temporary files provide isolated per-test inputs and outputs.
- The test feeds LLD ELF either LLVM bitcode from `opt`/`llvm-as` or native objects from `llvm-mc`, then validates linker products with LLVM readers or disassemblers.
- For MIPS coverage, integration points include architecture-specific relocation classification, GOT layout, ABI flags, dynamic table tags, and readelf decoding.

## Risks
- Small changes in LLD symbol visibility, archive extraction, relocation scanning, layout, or LTO internalization can invalidate this test because expected names and section data are precise.
- FileCheck patterns are part of the contract; overly broad updates may miss regressions, while over-specific addresses/orderings can create brittle failures after legitimate layout changes.

## Test and Build Signals
- Required lit gating is visible through: `REQUIRES: mips`.
- Build/test signal is successful execution of all 9 logical `RUN:` command(s) under lit, including all FileCheck validations.
- Expected output is verified by FileCheck prefixes: `O32`, `N32`, `N64`.
