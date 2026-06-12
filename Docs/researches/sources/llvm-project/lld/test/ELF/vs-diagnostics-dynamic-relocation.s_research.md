# Research: sources/llvm-project/lld/test/ELF/vs-diagnostics-dynamic-relocation.s

## Purpose
This lit regression test covers ELF symbol versioning, visibility, and version-script diagnostics for `vs-diagnostics-dynamic-relocation.s`. The checked contract includes relocation or access forms such as `R_X86_64_64`.

## Important APIs/Data Structures
- assembler/source directives: `.quad`, `.section`, `.byte`, `.long`, `.short`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64`, `-shared`, `--vs-diagnostics`, `--implicit-check-not=error`.
- relocation/symbol access forms: `R_X86_64_64`.
- ELF sections or synthetic sections referenced: `.debug_abbrev`, `.debug_info`, `.debug_line`.
- symbols, labels, or IR functions under test: `foo`, `bar`.
- versioning structures include version definitions/requirements, version scripts, `.symver` aliases, and dynamic symbol metadata.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o; not ld.lld -shared --vs-diagnostics %t.o -o /dev/null 2>&1 | FileCheck %s --implicit-check-not=error:`.
- At least one command is intentionally negative and must fail with the checked diagnostic output.
- Assembly or IR execution shape is represented by labels/functions: `foo`, `bar`.
- FileCheck expectation groups include `CHECK`, `CHECK-NEXT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64`.
- tool dependencies: `llvm-mc`, `ld.lld`, `FileCheck`, `not`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Symbol versioning machinery: version-script parser, symbol binding/visibility, `.gnu.version*` sections, and diagnostics for duplicate or undefined versions.
- Diagnostic formatting, warning/error classification, source location reporting, and FileCheck-stable message text.

## Risks
- Diagnostic wording, exit status, and stderr/stdout routing are part of the regression contract.
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.
- Output ordering and path spelling are part of FileCheck expectations and can break when driver reporting changes.

## Test/Build Signals
- RUN lines: 2; FileCheck/expectation lines mentioning CHECK: 8.
- Negative-link coverage: yes; disassembly inspection: no; ELF/symbol metadata inspection: no.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
