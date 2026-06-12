# Research: sources/llvm-project/lld/test/MachO/force-load-swift-libs.ll
## Purpose
This file is a Mach-O lld lit test covering Swift autolink force-loading. It acts as a positive behavior regression test across x86_64-apple-darwin, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-rf`, `-filetype=obj`, `-triple=x86_64-apple-darwin`, `-o`, `-lSystem`, `-force_load_swift_libs`, `-L`, `-why_load`, `--check-prefix=WHY-LOAD`, `--macho`, `--syms`, `--check-prefix=HAS-SWIFT`, `--check-prefix=NO-SWIFT`, `-lswiftFoo`.
- Symbols/data labels that shape assertions include `_swift_foo`.
- The file also defines embedded test inputs with `split-file` member names, which are part of the test data contract.

## Control Flow
- The lit script executes 16 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- Embedded split-file members drive the scenario: `lc-linker-opt.ll`, `no-lc-linker-opt.ll`, `swift-foo.s`.
- The successful path links an output and checks Mach-O metadata, symbol layout, section bytes, or debug/unwind records.

## Dependencies
- uses `split-file` to materialize multiple embedded input members.
- builds archive inputs with `llvm-ar`.
- assembles LLVM IR bitcode with `llvm-as`.
- uses `opt` to produce summary bitcode.
- depends on the standard `-lSystem` test-library linkage convention.

## Integration Points
- Integrates with the Mach-O driver, input-file parser, symbol table, writer layout, and LLVM lit/FileCheck regression harness.

## Risks
- Symbol spelling and demangling are checked through tool output; symbol-table ordering or visibility changes can affect this test.
- Architecture-specific relocation, stub, or header behavior is involved; changing target defaults may require updating expected output.
- The test relies on external LLVM inspection tools producing stable textual output.

## Test/Build Signals
- Toolchain exercised: `%lld`, `llvm-mc`, `llvm-objdump`, `FileCheck`, `split-file`, `llvm-as`, `opt`, `llvm-ar`.
- Link actions: 5 linker invocations, including 0 expected-failure path(s).
- Key options visible in RUN lines include `-rf`, `-filetype=obj`, `-triple=x86_64-apple-darwin`, `-o`, `-lSystem`, `-force_load_swift_libs`, `-L`, `-why_load`, `--check-prefix=WHY-LOAD`, `--macho`, `--syms`, `--check-prefix=HAS-SWIFT`, `--check-prefix=NO-SWIFT`, `-lswiftFoo`.
- Validation is FileCheck-driven in 6 pipeline step(s).
- The main build signal is command success/failure in the RUN script; there are no explicit CHECK lines in this file.
- Source size is 52 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
