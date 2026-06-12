# Research: sources/llvm-project/bolt/test/X86/dwarf5-shared-str-offset-base.s

## Purpose
Checks DWARF v5 handling when two compile units share the same `.debug_str_offsets` base and BOLT processes CUs in batches/threads.

## Important APIs/Data Structures
The assembly is built twice with `MAIN` selecting either a `main` CU or helper `_Z3foov` CU; both debug-info contributions point at the same string-offset base.

Source-level symbols observed: `main`, `_Z3foov`.

Relevant sections/directives observed: `.debug_abbrev`, `.debug_info`, `.debug_str_offsets`, `.debug_str`, `.debug_addr`, `".note.GNU-stack"`, `.debug_line`.

## Control Flow
BOLT updates debug sections with `--debug-thread-count=4 --cu-processing-batch-size=4`, then dwarfdump checks both CUs retain the same `DW_AT_str_offsets_base` and the final `.debug_str_offsets` size is stable.

## Dependencies
The test is a lit-style LLVM/BOLT regression. Declared platform or expected-result constraints:
- `REQUIRES: system-linux`
Toolchain dependencies are visible in the RUN lines and include the subset needed by this source, commonly `llvm-mc`, `%clang`/`%clangxx`, `ld.lld`, `llvm-bolt`, `llvm-dwarfdump`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, and profile helpers when present.

## Integration Points
This is an integration test for parallel CU processing, shared string-offset-table ownership, and debug-section size accounting.

## Risks
A bug could duplicate, drop, or independently rewrite shared string-offset bases, causing cross-CU string references to decode incorrectly.

## Test/Build Signals
Primary RUN directives:
- `RUN: llvm-mc --filetype=obj --triple x86_64 %s -o %tmain.o --defsym MAIN=0`
- `RUN: llvm-mc --filetype=obj --triple x86_64 %s -o %thelper.o`
- `RUN: %clang %cflags %tmain.o %thelper.o -o %tmain.exe`
- `RUN: llvm-bolt %tmain.exe -o %tmain.exe.bolt --update-debug-sections --debug-thread-count=4 --cu-processing-batch-size=4`
- `RUN: llvm-dwarfdump --debug-info %tmain.exe.bolt > %tout.text`
- `RUN: llvm-dwarfdump --show-section-sizes %tmain.exe >> %tout.text`
- `RUN: llvm-dwarfdump --show-section-sizes %tmain.exe.bolt >> %tout.text`
- `RUN: cat %tout.text | FileCheck %s`

Representative check anchors:
- `CHECK: DW_AT_str_offsets_base (0x[[#%.8x,ADDR:]]`
- `CHECK: DW_AT_str_offsets_base (0x[[#ADDR]]`
- `CHECK: .debug_str_offsets [[#ADDR2:]]`
- `CHECK: .debug_str_offsets [[#ADDR2]]`

