# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/dwo-relative-path.s

## Purpose

This hand-written x86 assembly test verifies that LLDB resolves a relative `DW_AT_dwo_name` relative to the binary/object location, not relative to LLDB's current working directory. It models a DWARF v5 skeleton unit and DWO payload for global variable `x`.

## Important APIs/Data Structures

Important data includes symbol `x` with value 10, a `DW_TAG_skeleton_unit`, `DW_AT_comp_dir` set to `.`, `DW_AT_dwo_name` set to `dwo-relative-path.dwo`, `.debug_str_offsets`, `.debug_addr`, `.debug_info.dwo`, and `.debug_abbrev.dwo`. The commands use `llvm-mc`, `llvm-objcopy --split-dwo`, LLDB `target var x`, and FileCheck.

## Control Flow

The lit flow assembles `%t.dir/obj.o`, splits DWO contents into `%t.dir/dwo-relative-path.dwo`, changes the process directory away from `%t.dir`, and launches LLDB on `%t.dir/obj.o`. LLDB must find the adjacent DWO via the object file's directory and then read `x = 10` from the debug information and data section.

## Dependencies

It depends on x86 assembly support, LLVM MC, llvm-objcopy split-DWO behavior, DWARF v5 forms such as `DW_FORM_strx1`, LLDB's DWO loader, and FileCheck. The `REQUIRES: x86` line constrains the target.

## Integration Points

The test integrates with LLDB's separate DWO file search logic and target-variable evaluation for globals in split DWARF. It complements the C DWO-search-path tests by using a minimal hand-written object where the relative path semantics are precise.

## Risks

A regression could search relative to the debugger launch directory and miss the DWO, or parse the skeleton/DWO pairing incorrectly because of string-offset, address-base, or unit-signature handling. Because the object itself is relocatable, address-base interpretation also matters for the variable location expression.

## Test and Build Signals

The passing signal is exactly the LLDB batch output containing `x = 10` after a deliberate `cd ../..`. Build signals are successful `llvm-mc` assembly and successful `llvm-objcopy --split-dwo`.
