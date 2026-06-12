# Research: sources/llvm-project/lld/test/ELF/merge-addr.s

## Purpose
`merge-addr.s` is a lit regression test for mergeable input sections and string/data coalescing. The observable contract is encoded with FileCheck prefixes such as `CHECK`, `OBJDUMP`, `OBJDUMP0`, `OBJDUMP2`.
It uses only the embedded LLVM IR or assembly plus `RUN:` commands to drive LLD ELF and compare the resulting diagnostics, symbols, sections, relocations, or generated LTO artifacts.

## Important APIs and Data Structures
- Primary exercised mechanisms: `shared object output`, `ELF assembly directives`, `FileCheck pattern contract`.
- Test tools/APIs: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `llvm-objdump`.
- Notable symbols and labels: `abc`, `a`, `bc`.
- Important assembler/directive data: `.data:`, `.section cst4,"aM",@progbits,4`, `.long 42`, `.section str,"aMS",@progbits,1`, `.data`, `.quad cst4 + 6`, `.quad a`, `.quad bc`.
- FileCheck namespaces: `CHECK`, `OBJDUMP`, `OBJDUMP0`, `OBJDUMP2`.

## Control Flow
- The lit flow has 8 logical `RUN:` command(s). It builds temporary bitcode/object inputs, invokes `ld.lld`, and inspects output with LLVM utilities or FileCheck.
- Command sample: `llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o`
- Command sample: `ld.lld %t.o -o %t.so -shared --section-start cst4=0x800 --section-start str=0x1000`
- Command sample: `llvm-readelf -r -S %t.so | FileCheck %s`
- Command sample: `llvm-objdump -s %t.so | FileCheck %s --check-prefix=OBJDUMP`
- Command sample: `ld.lld %t.o -o %t0.so -O0 -shared --section-start cst4=0x800 --section-start str=0x1000`
- Additional commands cover alternate modes or negative cases; 3 command(s) are part of the same source-local test flow.
- Covered link/output modes include: `shared link`, `relocatable link`.

## Dependencies
- Lit constraints/directives: `REQUIRES: x86`.
- Target/triple coverage: `x86_64`.
- Depends on the LLVM test toolchain named in `RUN:` lines, especially `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `llvm-objdump`.
- The semantic dependency is LLD ELF behavior for the feature named by the file and encoded in its checks.

## Integration Points
- Integrated through LLVM lit: `%s`, `%t`, `%p`, and temporary files provide isolated per-test inputs and outputs.
- The test feeds LLD ELF either LLVM bitcode from `opt`/`llvm-as` or native objects from `llvm-mc`, then validates linker products with LLVM readers or disassemblers.
- For mergeable-section coverage, integration points include input-section piece splitting, string/data deduplication, relocation-to-piece accounting, and garbage collection.

## Risks
- Small changes in LLD symbol visibility, archive extraction, relocation scanning, layout, or LTO internalization can invalidate this test because expected names and section data are precise.
- FileCheck patterns are part of the contract; overly broad updates may miss regressions, while over-specific addresses/orderings can create brittle failures after legitimate layout changes.
- Target-specific tests depend on assembler, disassembler, relocation, and ABI conventions for the listed triples; cross-target default changes can affect outputs.

## Test and Build Signals
- Required lit gating is visible through: `REQUIRES: x86`.
- Build/test signal is successful execution of all 8 logical `RUN:` command(s) under lit, including all FileCheck validations.
- Expected output is verified by FileCheck prefixes: `CHECK`, `OBJDUMP`, `OBJDUMP0`, `OBJDUMP2`.
- Inspection signal comes from LLVM binary/IR readers, so linker output and decoded metadata/symbol tables must remain stable.
