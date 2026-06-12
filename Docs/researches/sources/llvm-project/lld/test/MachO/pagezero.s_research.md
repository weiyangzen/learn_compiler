# Research: sources/llvm-project/lld/test/MachO/pagezero.s

## Purpose
Checks Mach-O pagezero defaults and `-pagezero_size` behavior for executable outputs. The file is a lit-style regression test for `__PAGEZERO` segment sizing.

## Important APIs/Data Structures
`-pagezero_size`, segment headers, `__PAGEZERO`, `llvm-objdump --macho --all-headers`, and page-aligned addresses. Source-local sections include None called out explicitly in this source. Source-local symbols/directives include `_main`.

## Control Flow
The assembly is linked with default and explicit pagezero settings; Mach-O headers are dumped and checked for the expected segment presence, size, and following segment placement.
The RUN pipeline has 15 command lines; it starts with `rm -rf %t; mkdir %t` and finishes with `llvm-readobj --macho-segment %t/arm64_32-misalign-16K | FileCheck %s -D#VMSIZE=0x4000 -D#SIZE=56`.

## Dependencies
Uses `llvm-mc`, `%lld`, `llvm-objdump`, and `FileCheck` under the file requirements.
Additional source-local dependency signals: constraints: REQUIRES: x86, aarch64; tools: `llvm-mc`, `%lld`, `llvm-readobj`, `FileCheck`.

## Integration Points
Covers OutputSegment creation and address assignment for the first reserved segment.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
Wrong pagezero sizing shifts every later virtual address and can break platform ABI expectations.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
Header checks for `__PAGEZERO` and subsequent segments provide the build signal.
Additional signals: check prefixes: `CHECK-ZERO`, `LINK`; sample expected output: `REQUIRES: x86, aarch64`; `RUN: rm -rf %t; mkdir %t`; `RUN: llvm-mc -filetype=obj -triple=x86_64-apple-darwin %s -o %t/x86_64.o`.
