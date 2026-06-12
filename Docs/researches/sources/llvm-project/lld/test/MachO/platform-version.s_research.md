# Research: sources/llvm-project/lld/test/MachO/platform-version.s

## Purpose
Validates `-platform_version` parsing, emitted load commands, and error handling for platform/version combinations. The file is a lit-style regression test for Mach-O platform and minimum-version load commands.

## Important APIs/Data Structures
`-platform_version`, deployment/min SDK versions, `LC_BUILD_VERSION`, legacy min-version load commands, `llvm-objdump --macho --all-headers`, and diagnostics. Source-local sections include None called out explicitly in this source. Source-local symbols/directives include `_main`.

## Control Flow
The test assembles a minimal object, links with several platform-version options, dumps headers, and checks both valid load-command contents and invalid-option errors.
The RUN pipeline has 54 command lines; it starts with `llvm-mc -filetype=obj -triple=x86_64-apple-darwin %s -o %t.o` and finishes with `| FileCheck --check-prefix=FAIL-TOOMANY %s`.

## Dependencies
Uses `llvm-mc`, `%lld` or `%no-arg-lld`, `llvm-objdump`, and `FileCheck`.
Additional source-local dependency signals: constraints: REQUIRES: x86; tools: `llvm-mc`, `%no-arg-lld`, `FileCheck`.

## Integration Points
Covers Mach-O driver option parsing and header/load-command writer behavior.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
Incorrect platform metadata can make binaries unloadable or accepted for the wrong OS/SDK.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
Header FileCheck prefixes and negative diagnostic checks validate success and failure paths.
Additional signals: check prefixes: `FAIL-MALFORM`, `FAIL-MISSING`, `FAIL-PLATFORM`, `FAIL-TODO`, `FAIL-TOOMANY`; sample expected output: `REQUIRES: x86`; `RUN: llvm-mc -filetype=obj -triple=x86_64-apple-darwin %s -o %t.o`; `RUN: not %no-arg-lld -arch x86_64 -o %t %t.o 2>&1 \`.
