# Research: sources/llvm-project/lld/test/ELF/vs-diagnostics-undefined-symbol-3.s

## Purpose
This lit regression test covers ELF symbol versioning, visibility, and version-script diagnostics for `vs-diagnostics-undefined-symbol-3.s`. Source comments identify the scenario: ERR: undef3.s(15): error: undefined symbol: foo WARN: undef3.s(15): warning: undefined symbol: foo ERR: /tmp{{/|\\}}undef3.s(20): error: undefined symbol: bar. The checked contract is driven by options such as `-mc`, `-filetype=obj`, `-triple=x86_64-pc-linux`, `--vs-diagnostics`, `-check-prefix=ERR`, `-check-prefix=CHECK`.

## Important APIs/Data Structures
- assembler/source directives: `.global`, `.text`, `.section`, `.byte`, `.long`, `.short`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64-pc-linux`, `--vs-diagnostics`, `-check-prefix=ERR`, `-check-prefix=CHECK`, `--warn-unresolved-symbols`, `-check-prefix=WARN`.
- ELF sections or synthetic sections referenced: `.text`, `.debug_abbrev`, `.debug_info`, `.debug_line`.
- symbols, labels, or IR functions under test: `_start`.
- versioning structures include version definitions/requirements, version scripts, `.symver` aliases, and dynamic symbol metadata.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t1.o; not ld.lld --vs-diagnostics %t1.o -o /dev/null 2>&1 \; | FileCheck -check-prefix=ERR -check-prefix=CHECK %s; ld.lld --vs-diagnostics --warn-unresolved-symbols %t1.o -o %tout 2>&1 \; ... (5 RUN lines total)`.
- At least one command is intentionally negative and must fail with the checked diagnostic output.
- Assembly or IR execution shape is represented by labels/functions: `_start`.
- FileCheck expectation groups include `ERR`, `WARN`, `CHECK`, `CHECK-NEXT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-pc-linux`.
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
- RUN lines: 5; FileCheck/expectation lines mentioning CHECK: 4.
- Negative-link coverage: yes; disassembly inspection: no; ELF/symbol metadata inspection: no.
- Shared-library link coverage: no; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
