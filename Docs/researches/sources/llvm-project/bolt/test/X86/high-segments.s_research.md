# Research: sources/llvm-project/bolt/test/X86/high-segments.s

## Purpose
Tests use of `--custom-allocation-vma` when a binary has a very high mapped segment that would otherwise make BOLT's default allocation impractical.

## Important APIs/Data Structures
The split-file input creates a huge `.my.reserved.section` at `1<<40` via linker script, plus normal `_start`/`main` code at ordinary text addresses.

Source-level symbols observed: `reserved_space`, `main`, `_start`.

Relevant sections/directives observed: `is`, `.my.reserved.section`, `1<<40`.

## Control Flow
BOLT rewrites the linked no-PIE executable with `--custom-allocation-vma=0x700000`, demonstrating that new code/data can be placed in a user-supplied reachable region.

## Dependencies
The test is a lit-style LLVM/BOLT regression. Declared platform or expected-result constraints:
- No explicit REQUIRES/XFAIL/UNSUPPORTED directive appears in the listed file.
Toolchain dependencies are visible in the RUN lines and include the subset needed by this source, commonly `llvm-mc`, `%clang`/`%clangxx`, `ld.lld`, `llvm-bolt`, `llvm-dwarfdump`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, and profile helpers when present.

## Integration Points
It integrates custom allocation VMA selection, linker-script segment layout, and relocation-range constraints.

## Risks
Without the custom VMA path, BOLT may allocate after the high segment and produce branches or relocations that cannot reach normal text.

## Test/Build Signals
Primary RUN directives:
- `RUN: split-file %s %t`
- `RUN: llvm-mc -filetype=obj -triple x86_64-unknown-unknown %t/main.s -o %t.o`
- `RUN: %clang %cflags -no-pie %t.o -o %t.exe -Wl,-T %t/main.ls`
- `RUN: llvm-bolt %t.exe -o %t.bolt --custom-allocation-vma=0x700000`

Representative check anchors:
- The test is primarily success/failure driven rather than FileCheck-anchor driven.

