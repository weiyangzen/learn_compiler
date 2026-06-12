# Research: sources/llvm-project/bolt/test/X86/dwarf5-two-cus.s

## Purpose
Ensures BOLT can update DWARF v5 debug info for an executable with two CUs while forced inlining crosses CU boundaries.

## Important APIs/Data Structures
The file supplies the main CU and links an input helper assembly CU; debug info includes call-site/origin metadata, addr tables, and string offsets.

Source-level symbols observed: `main`.

Relevant sections/directives observed: `.debug_abbrev`, `.debug_info`, `.debug_str_offsets`, `.debug_str`, `.debug_addr`, `".note.GNU-stack"`, `.debug_line`.

## Control Flow
BOLT runs with `--update-debug-sections --force-inline=_Z3fooi`; FileCheck requires no BOLT errors/warnings and an informational inlining count.

## Dependencies
The test is a lit-style LLVM/BOLT regression. Declared platform or expected-result constraints:
- `REQUIRES: system-linux`
Toolchain dependencies are visible in the RUN lines and include the subset needed by this source, commonly `llvm-mc`, `%clang`/`%clangxx`, `ld.lld`, `llvm-bolt`, `llvm-dwarfdump`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, and profile helpers when present.

## Integration Points
It integrates the inliner, call-site debug metadata, CU-local address/string tables, and linked helper debug info.

## Risks
The risk is stale cross-CU DIE references or call-origin metadata after inlining, especially when one CU is supplied from an external input file.

## Test/Build Signals
Primary RUN directives:
- `RUN: llvm-mc -dwarf-version=5 -filetype=obj -triple x86_64-unknown-linux %s -o %t-main.o`
- `RUN: llvm-mc -dwarf-version=5 -filetype=obj -triple x86_64-unknown-linux %p/Inputs/dwarf5_helper.s -o %thelper.o`
- `RUN: %clang %cflags -gdwarf-5 -Wl,-q %t-main.o %thelper.o -o %t.exe`
- `RUN: llvm-bolt %t.exe --update-debug-sections --force-inline=_Z3fooi \`
- `RUN:   -o %t.bolt | FileCheck %s`

Representative check anchors:
- `CHECK-NOT: BOLT-ERROR`
- `CHECK-NOT: BOLT-WARNING`
- `CHECK: BOLT-INFO: inlined {{[0-9]+}} calls at {{[1-9][0-9]*}} call sites`

