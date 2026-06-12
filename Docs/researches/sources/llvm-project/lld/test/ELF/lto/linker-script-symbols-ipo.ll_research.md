# Research: sources/llvm-project/lld/test/ELF/lto/linker-script-symbols-ipo.ll

## Purpose
`linker-script-symbols-ipo.ll` is a lit regression test for ELF linker behavior. The observable contract is encoded with FileCheck prefixes such as `IPO`, `NOIPO`.
It uses only the embedded LLVM IR or assembly plus `RUN:` commands to drive LLD ELF and compare the resulting diagnostics, symbols, sections, relocations, or generated LTO artifacts.
Source comments identify the intended scenario: Check that without linkerscript bar is inlined.; Check that LTO does not do IPO for symbols assigned by script..

## Important APIs and Data Structures
- Primary exercised mechanisms: `save-temps pipeline artifacts`, `LLVM IR module syntax`, `FileCheck pattern contract`.
- Test tools/APIs: `llvm-as`, `echo`, `ld.lld`, `llvm-objdump`, `FileCheck`.
- Notable symbols and labels: `bar`, `foo`.
- Important assembler/directive data: `.text:`.
- FileCheck namespaces: `IPO`, `NOIPO`.

## Control Flow
- The lit flow has 7 logical `RUN:` command(s). It builds temporary bitcode/object inputs, invokes `ld.lld`, and inspects output with LLVM utilities or FileCheck.
- Command sample: `llvm-as %s -o %t1.o`
- Command sample: `llvm-as %S/Inputs/linker-script-symbols-ipo.ll -o %t2.o`
- Command sample: `echo "bar = foo;" > %t.script`
- Command sample: `ld.lld %t1.o %t2.o -o %t3 -save-temps`
- Command sample: `llvm-objdump --no-print-imm-hex -d %t3 | FileCheck %s --check-prefix=IPO`
- Additional commands cover alternate modes or negative cases; 2 command(s) are part of the same source-local test flow.
- Covered link/output modes include: `save-temps`.

## Dependencies
- Lit constraints/directives: `REQUIRES: x86`.
- Target/triple coverage: `x86_64-unknown-linux-gnu`.
- External test inputs referenced by this file: `Inputs/linker-script-symbols-ipo.ll`.
- Depends on the LLVM test toolchain named in `RUN:` lines, especially `llvm-as`, `echo`, `ld.lld`, `llvm-objdump`, `FileCheck`.
- The semantic dependency is LLD ELF behavior for the feature named by the file and encoded in its checks.

## Integration Points
- Integrated through LLVM lit: `%s`, `%t`, `%p`, and temporary files provide isolated per-test inputs and outputs.
- The test feeds LLD ELF either LLVM bitcode from `opt`/`llvm-as` or native objects from `llvm-mc`, then validates linker products with LLVM readers or disassemblers.
- Within LLD this maps to the ELF LTO pipeline, including symbol resolution before optimization, internalization/export policy, backend code generation, and optional ThinLTO index handling.

## Risks
- Small changes in LLD symbol visibility, archive extraction, relocation scanning, layout, or LTO internalization can invalidate this test because expected names and section data are precise.
- FileCheck patterns are part of the contract; overly broad updates may miss regressions, while over-specific addresses/orderings can create brittle failures after legitimate layout changes.
- Target-specific tests depend on assembler, disassembler, relocation, and ABI conventions for the listed triples; cross-target default changes can affect outputs.
- LTO tests are sensitive to optimization pipeline changes, pass-manager defaults, summary metadata semantics, and save-temps filename conventions.

## Test and Build Signals
- Required lit gating is visible through: `REQUIRES: x86`.
- Build/test signal is successful execution of all 7 logical `RUN:` command(s) under lit, including all FileCheck validations.
- Expected output is verified by FileCheck prefixes: `IPO`, `NOIPO`.
- Inspection signal comes from LLVM binary/IR readers, so linker output and decoded metadata/symbol tables must remain stable.
