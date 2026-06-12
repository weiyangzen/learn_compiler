# Research: sources/llvm-project/lld/test/ELF/vs-diagnostics-versionscript.s

## Purpose
This lit regression test covers ELF symbol versioning, visibility, and version-script diagnostics for `vs-diagnostics-versionscript.s`. The checked contract is driven by options such as `--vs-diagnostics`, `--version-script`, `-DSCRIPT=`.

## Important APIs/Data Structures
- linker and tool options: `--vs-diagnostics`, `--version-script`, `-DSCRIPT=`.
- versioning structures include version definitions/requirements, version scripts, `.symver` aliases, and dynamic symbol metadata.

## Control Flow
- Lit drives the test through: `echo "\"" > %/terr1.script; not ld.lld --vs-diagnostics --version-script %/terr1.script 2>&1 | \; FileCheck %s -DSCRIPT="%/terr1.script"`.
- At least one command is intentionally negative and must fail with the checked diagnostic output.
- FileCheck expectation groups include `CHECK`.

## Dependencies
- tool dependencies: `ld.lld`, `FileCheck`, `not`, `echo`.

## Integration Points
- Symbol versioning machinery: version-script parser, symbol binding/visibility, `.gnu.version*` sections, and diagnostics for duplicate or undefined versions.
- Diagnostic formatting, warning/error classification, source location reporting, and FileCheck-stable message text.

## Risks
- Diagnostic wording, exit status, and stderr/stdout routing are part of the regression contract.
- Version-script wildcard precedence, symbol visibility, and dynamic version table layout can change subtly when symbol resolution is refactored.
- Output ordering and path spelling are part of FileCheck expectations and can break when driver reporting changes.

## Test/Build Signals
- RUN lines: 3; FileCheck/expectation lines mentioning CHECK: 1.
- Negative-link coverage: yes; disassembly inspection: no; ELF/symbol metadata inspection: no.
- Shared-library link coverage: no; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
