# Research: sources/llvm-project/lld/test/ELF/lto/opt-remarks-incomplete.ll

## Purpose
`opt-remarks-incomplete.ll` is a lit regression test for optimization remarks emission. The observable contract is encoded with FileCheck prefixes such as `REMARK`.
It uses only the embedded LLVM IR or assembly plus `RUN:` commands to drive LLD ELF and compare the resulting diagnostics, symbols, sections, relocations, or generated LTO artifacts.
Source comments identify the intended scenario: Ensure passing --plugin-opt=emit-llvm to lld, LTO should not emit; incomplete optimization remarks for dead functions.; --- main.ll.

## Important APIs and Data Structures
- Primary exercised mechanisms: `LTO plugin option compatibility`, `LLVM IR module syntax`, `FileCheck pattern contract`.
- Test tools/APIs: `split-file`, `opt`, `rm`, `ld.lld`, `FileCheck`.
- Notable symbols and labels: `_start`, `live1`, `live2`, `dead2`, `dead1`.
- Important assembler/directive data: `.module.flags = !{!3, !4, !5}`.
- FileCheck namespaces: `REMARK`.

## Control Flow
- The lit flow has 6 logical `RUN:` command(s). It builds temporary bitcode/object inputs, invokes `ld.lld`, and inspects output with LLVM utilities or FileCheck.
- Command sample: `split-file %s %t.dir`
- Command sample: `opt -module-summary %t.dir/main.ll -o %t1.o`
- Command sample: `opt -module-summary %t.dir/other.ll -o %t2.o`
- Command sample: `rm -f %t.yaml`
- Command sample: `ld.lld --plugin-opt=emit-llvm --opt-remarks-filename %t.yaml %t1.o %t2.o -o %t`
- Additional commands cover alternate modes or negative cases; 1 command(s) are part of the same source-local test flow.

## Dependencies
- Lit constraints/directives: `REQUIRES: x86`.
- Target/triple coverage: `x86_64-unknown-linux-gnu`.
- Depends on the LLVM test toolchain named in `RUN:` lines, especially `split-file`, `opt`, `rm`, `ld.lld`, `FileCheck`.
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
- Build/test signal is successful execution of all 6 logical `RUN:` command(s) under lit, including all FileCheck validations.
- Expected output is verified by FileCheck prefixes: `REMARK`.
