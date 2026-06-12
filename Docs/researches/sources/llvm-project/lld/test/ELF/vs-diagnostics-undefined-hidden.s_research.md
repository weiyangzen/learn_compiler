# Research: sources/llvm-project/lld/test/ELF/vs-diagnostics-undefined-hidden.s

## Purpose
This lit regression test covers ELF symbol versioning, visibility, and version-script diagnostics for `vs-diagnostics-undefined-hidden.s`. The checked contract is driven by options such as `-mc`, `-filetype=obj`, `-triple=x86_64`, `--vs-diagnostics`, `-shared`.

## Important APIs/Data Structures
- assembler/source directives: `.hidden`, `.protected`, `.text`, `.section`, `.byte`, `.long`, `.short`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64`, `--vs-diagnostics`, `-shared`.
- ELF sections or synthetic sections referenced: `.text`, `.debug_abbrev`, `.debug_info`, `.debug_line`.
- symbols, labels, or IR functions under test: `_start`.
- versioning structures include version definitions/requirements, version scripts, `.symver` aliases, and dynamic symbol metadata.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o; not ld.lld --vs-diagnostics -shared %t.o -o /dev/null 2>&1 \; | FileCheck %s`.
- At least one command is intentionally negative and must fail with the checked diagnostic output.
- Assembly or IR execution shape is represented by labels/functions: `_start`.
- FileCheck expectation groups include `CHECK`, `CHECK-NEXT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64`.
- tool dependencies: `llvm-mc`, `ld.lld`, `FileCheck`, `not`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Symbol versioning machinery: version-script parser, symbol binding/visibility, `.gnu.version*` sections, and diagnostics for duplicate or undefined versions.
- Undefined-symbol resolution policy, diagnostic rendering, suggestion logic, shared-library undefined handling, and option-controlled unresolved-symbol behavior.
- Diagnostic formatting, warning/error classification, source location reporting, and FileCheck-stable message text.

## Risks
- Diagnostic wording, exit status, and stderr/stdout routing are part of the regression contract.
- Undefined and weak symbols intentionally differ across executable, shared, relocatable, archive, and option-controlled links.
- Output ordering and path spelling are part of FileCheck expectations and can break when driver reporting changes.

## Test/Build Signals
- RUN lines: 3; FileCheck/expectation lines mentioning CHECK: 6.
- Negative-link coverage: yes; disassembly inspection: no; ELF/symbol metadata inspection: no.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
