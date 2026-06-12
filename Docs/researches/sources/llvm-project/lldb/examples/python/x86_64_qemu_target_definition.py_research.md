# Research: sources/llvm-project/lldb/examples/python/x86_64_qemu_target_definition.py

## Purpose

`x86_64_qemu_target_definition.py` provides a Linux x86_64 register definition tailored for QEMU user-mode gdb stubs that do not support register discovery packets. It mirrors the Linux definition except that it omits `orig_rax`.

## Important APIs and Data Structures

- `name_to_gcc_dwarf_regnum`, `name_to_gdb_regnum`, and `name_to_generic_regnum` provide register-number mappings.
- `x86_64_register_infos` lists packet-backed registers, FPU/vector registers, composite YMM registers, and subregister slices in the order expected by the QEMU stub.
- `get_reg_num()` returns mappings or `LLDB_INVALID_REGNUM`.
- `g_target_definition` caches the generated dictionary.
- `get_target_definition()` computes offsets, register-number annotations, register sets, Linux host info, G-packet size, and `breakpoint-pc-offset`.
- `get_dynamic_setting()` is LLDB's dynamic-setting hook.

## Control Flow

When LLDB requests `gdb-server-target-definition`, the script builds the target definition if needed. It scans the register table, assigns packet offsets to real registers, skips derived slices/composites, fills known numbering fields, records two register sets, and returns the cached result on subsequent calls.

## Dependencies

The script imports LLDB constants with `from lldb import *` and depends on the gdb-remote plugin's Python target-definition schema. Its assumptions match x86_64 Linux QEMU user-mode register packets.

## Integration Points

Users point `plugin.process.gdb-remote.target-definition-file` at this script before connecting to QEMU. The file bridges LLDB's generic gdb-remote client with a stub that exposes x86_64 Linux registers but not the Linux `orig_rax` slot.

## Risks

Using the Linux definition against QEMU, or this definition against a stub that includes `orig_rax`, shifts packet offsets and corrupts later register reads. The table remains manually maintained, so vector composites and subregister slices need validation when register layouts change. The file also contains a spelling error in the comment (`absense`), but not in executable behavior.

## Test/Build Signals

Signals include a QEMU user-mode gdb connection with no register-discovery packets, correct `register read` output for GPR/FPU/vector registers, no stray `orig_rax` slot, valid PC/SP aliases, and correct breakpoint stepping behavior with `breakpoint-pc-offset = -1`.
