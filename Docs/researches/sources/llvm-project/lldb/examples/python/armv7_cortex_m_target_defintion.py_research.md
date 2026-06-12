# Research: sources/llvm-project/lldb/examples/python/armv7_cortex_m_target_defintion.py

## Purpose
This Python target-definition file supplies LLDB with register metadata for an ARMv7 Cortex-M style remote target when a GDB server does not support register-discovery packets. It is intended for the `plugin.process.gdb-remote.target-definition-file` setting.

## Important APIs/Data Structures
`name_to_dwarf_regnum` maps register names to DWARF/eh_frame register numbers, while `name_to_generic_regnum` maps selected registers to LLDB generic register roles such as PC, SP, FP, RA, and argument registers. `armv7_register_infos` is the register table consumed by LLDB, with fields such as `name`, `set`, `bitsize`, `encoding`, `format`, and `alt-name`.

`get_target_definition` lazily fills `g_target_definition` with register offsets, `gcc` and `ehframe` numbers, generic numbers, register sets, host info, and `g-packet-size`. `get_dynamic_setting` returns this dictionary for the `gdb-server-target-definition` setting name.

## Control Flow
When LLDB asks for the dynamic setting, `get_dynamic_setting` calls `get_target_definition`. The first call walks the register list in order, assigns byte offsets to non-slice/non-composite registers, augments each register with DWARF and generic numbering where available, then caches the resulting dictionary. Later calls return the cached dictionary.

## Dependencies
The file imports all names from `lldb` and depends on LLDB constants such as `LLDB_REGNUM_GENERIC_PC`, `LLDB_INVALID_REGNUM`, `eEncodingUint`, `eFormatAddressInfo`, and `eByteOrderLittle`. It assumes LLDB's gdb-remote plugin accepts Python dictionaries in this target-definition shape.

## Integration Points
Users configure it with `settings set plugin.process.gdb-remote.target-definition-file /path/to/file.py` before connecting with `gdb-remote`. LLDB uses it only when the remote server does not provide `qRegisterInfo` data.

## Risks
The filename contains `defintion` rather than `definition`, which users must match exactly. `get_reg_num` is defined twice identically. The header comment says the file implements x86_64 Darwin registers even though the contents are ARMv7 Cortex-M oriented. Offsets use `/`, which yields floats in Python 3; if LLDB expects integer offsets, this may need `//`. The register list includes `r8`, but the DWARF map jumps from `r7` to `r9`, so `r8` has no DWARF mapping here.

## Test/Build Signals
There is no build step. Validation requires configuring LLDB's gdb-remote target definition setting, connecting to a server that lacks register discovery, and confirming LLDB displays the declared general-purpose registers with correct offsets and generic PC/SP/FP/RA roles.
