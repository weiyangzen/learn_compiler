# Research: sources/llvm-project/lldb/examples/python/x86_64_target_definition.py

## Purpose

`x86_64_target_definition.py` supplies a Darwin/macOS x86_64 register definition for LLDB's `plugin.process.gdb-remote.target-definition-file` setting when a remote GDB server cannot answer register discovery packets.

## Important APIs and Data Structures

- `name_to_gcc_dwarf_regnum`, `name_to_gdb_regnum`, and `name_to_generic_regnum` map register names to compiler/DWARF, GDB, and LLDB generic register numbers.
- `get_reg_num()` returns a mapped register number or `LLDB_INVALID_REGNUM`.
- `x86_64_register_infos` is the authoritative register table, including GPRs, flags/segments, x87/FPU state, XMM/YMM data, composite YMM upper halves, and subregister slices.
- `g_target_definition` caches the computed target-definition dictionary.
- `get_target_definition()` assigns offsets, register numbers, register sets, host triple, endian, and G-packet size.
- `get_dynamic_setting()` returns the definition for `gdb-server-target-definition`.

## Control Flow

LLDB calls `get_dynamic_setting()` for the target-definition setting. The first call builds and caches a dictionary. The builder iterates `x86_64_register_infos`, assigns sequential offsets only to physical packet registers, skips offset assignment for `slice` and `composite` pseudo-registers, fills register-number fields from the mapping dictionaries, and records Darwin host info.

## Dependencies

The file imports `from lldb import *` for encoding, format, byte-order, generic-register, and invalid-register constants. It assumes LLDB's gdb-remote plugin will consume Python dictionaries with `sets`, `registers`, `host-info`, and `g-packet-size` keys.

## Integration Points

Users set this file through `settings set plugin.process.gdb-remote.target-definition-file ...` before `gdb-remote`. It is only used when remote register discovery is unavailable. The reported triple is `x86_64-apple-macosx`, making it the Darwin counterpart to the Linux and QEMU files in this directory.

## Risks

The table is large and manually maintained; an incorrect offset, register number, slice, or composite expression will corrupt register display and G-packet decoding. The file contains a duplicated `get_reg_num()` definition, which is harmless but signals maintenance drift. The hard-coded Darwin triple and little-endian assumption are only appropriate for matching stubs.

## Test/Build Signals

Signals include LLDB accepting the file as a target-definition setting, remote attach succeeding against a stub without `qRegisterInfo`, correct GPR/FPU/vector register display, sane subregister slicing, and `g-packet-size` matching the stub's packet layout.
