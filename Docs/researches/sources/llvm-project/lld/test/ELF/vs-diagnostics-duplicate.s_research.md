# Research: sources/llvm-project/lld/test/ELF/vs-diagnostics-duplicate.s

## Purpose
This lit regression test covers ELF symbol versioning, visibility, and version-script diagnostics for `vs-diagnostics-duplicate.s`. Source comments identify the scenario: Case 1. The source locations are unknown for both symbols. Case 2. Both symbols have full source location. Case 3. For the second definition of `baz` we know only the source file found in a STT_FILE symbol.. The checked contract is driven by options such as `-mc`, `-filetype=obj`, `-triple=x86_64-unknown-linux`, `-diagnostics-duplicate2.s`, `-diagnostics-duplicate3.s`, `--vs-diagnostics`.

## Important APIs/Data Structures
- assembler/source directives: `.global`, `.text`, `.section`, `.byte`, `.long`, `.short`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64-unknown-linux`, `-diagnostics-duplicate2.s`, `-diagnostics-duplicate3.s`, `--vs-diagnostics`, `--threads=1`.
- ELF sections or synthetic sections referenced: `.text`, `.debug_abbrev`, `.debug_info`, `.debug_line`.
- symbols, labels, or IR functions under test: `_start`, `foo`, `bar`, `baz`, `qux`.
- versioning structures include version definitions/requirements, version scripts, `.symver` aliases, and dynamic symbol metadata.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t1.o; llvm-mc -filetype=obj -triple=x86_64-unknown-linux %S/Inputs/vs-diagnostics-duplicate2.s -o %t2.o; llvm-mc -filetype=obj -triple=x86_64-unknown-linux %S/Inputs/vs-diagnostics-duplicate3.s -o %t3.o; not ld.lld --vs-diagnostics --threads=1 %t1.o %t2.o %t3.o -o /dev/null 2>&1 | FileCheck %s`.
- At least one command is intentionally negative and must fail with the checked diagnostic output.
- Assembly or IR execution shape is represented by labels/functions: `_start`, `foo`, `bar`, `baz`, `qux`.
- FileCheck expectation groups include `CHECK`, `CHECK-NEXT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-unknown-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `FileCheck`, `not`.
- external fixture inputs referenced: `%S/Inputs/vs-diagnostics-duplicate2.s`, `%S/Inputs/vs-diagnostics-duplicate3.s`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Symbol versioning machinery: version-script parser, symbol binding/visibility, `.gnu.version*` sections, and diagnostics for duplicate or undefined versions.
- Diagnostic formatting, warning/error classification, source location reporting, and FileCheck-stable message text.

## Risks
- Diagnostic wording, exit status, and stderr/stdout routing are part of the regression contract.
- Output ordering and path spelling are part of FileCheck expectations and can break when driver reporting changes.

## Test/Build Signals
- RUN lines: 4; FileCheck/expectation lines mentioning CHECK: 19.
- Negative-link coverage: yes; disassembly inspection: no; ELF/symbol metadata inspection: no.
- Shared-library link coverage: no; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
