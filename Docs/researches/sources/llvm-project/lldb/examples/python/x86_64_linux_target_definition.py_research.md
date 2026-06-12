# Research: sources/llvm-project/lldb/examples/python/x86_64_linux_target_definition.py

## Purpose

`x86_64_linux_target_definition.py` supplies a Linux x86_64 register definition for LLDB's gdb-remote plugin when a remote server lacks register discovery support.

## Important APIs and Data Structures

- `name_to_gcc_dwarf_regnum`, `name_to_gdb_regnum`, and `name_to_generic_regnum` map register names to DWARF/GCC, GDB, and LLDB generic numbers.
- `x86_64_register_infos` describes GPRs, `orig_rax`, flags, segment registers, FPU/x87 state, XMM/YMM registers, composite registers, and byte/word/dword subregister slices.
- `get_reg_num()` handles missing mappings through `LLDB_INVALID_REGNUM`.
- `get_target_definition()` materializes the cached target definition, register offsets, register sets, Linux host info, G-packet size, and `breakpoint-pc-offset`.
- `get_dynamic_setting()` exposes the computed definition to LLDB for `gdb-server-target-definition`.

## Control Flow

The file is passive until LLDB asks for the dynamic setting. The target builder walks the register table once, assigning byte offsets to packet-backed registers and not to slices/composites. It then annotates each register with GCC/DWARF, generic, and GDB numbering when a mapping exists. The resulting dictionary is cached globally.

## Dependencies

The file depends on LLDB constants imported via `from lldb import *`, including encodings, formats, byte order, generic register numbers, and `LLDB_INVALID_REGNUM`. It assumes LLDB's gdb-remote target-definition contract and Linux x86_64 remote-stub G-packet layout.

## Integration Points

This file is selected with `plugin.process.gdb-remote.target-definition-file` before connecting to a Linux x86_64 remote server that does not report register metadata. It is closely related to `x86_64_qemu_target_definition.py`; the Linux version includes `orig_rax`.

## Risks

Register packet compatibility is all-or-nothing: any drift from the remote stub layout makes later registers decode incorrectly. `orig_rax` presence distinguishes Linux kernel/user stubs from QEMU user-mode behavior. Hard-coded little-endian Linux host info and `breakpoint-pc-offset = -1` must match LLDB gdb-remote expectations.

## Test/Build Signals

Signals include successful `gdb-remote` connection with this setting, `register read` showing correct GPR/FPU/vector values, `orig_rax` reading in the expected slot, correct aliases for PC/SP/FP/arguments, and G-packet size matching the remote packet.
