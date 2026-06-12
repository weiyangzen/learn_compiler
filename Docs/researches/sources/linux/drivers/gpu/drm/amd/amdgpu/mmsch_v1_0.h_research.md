# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/mmsch_v1_0.h

## Purpose
This header defines the version 1.0/1.1 MMSCH firmware initialization table ABI and helper macros used to write register commands into a firmware-consumed table.

## Important APIs/Data Structures
It defines `MMSCH_VERSION`, `enum mmsch_v1_0_command_type`, init headers for VCE/UVD (`mmsch_v1_0_init_header`) and a v1.1 generic engine array (`mmsch_v1_1_init_header` with `mmsch_vf_eng_init_header`). Command structures cover direct writes, read-modify-writes, polling, indirect writes, and end markers. Inline helpers and macros insert direct write, direct read-modify-write, and direct poll commands.

## Control Flow
The insertion helpers fill a command struct, copy it to the current `init_table` pointer, then the macros advance `init_table` and `table_size` by the command size in dwords. Command execution itself is not in this header; MMSCH firmware interprets the populated table later.

## Dependencies
The header assumes standard integer types and `memcpy()` are available through previous kernel includes. It has no explicit include of its own.

## Integration Points
VCN/VCE/UVD initialization code includes this file when building MMSCH v1 init tables for virtualized or firmware-mediated media engine setup. The command type values and table layouts are an ABI with MMSCH firmware.

## Risks
The macros require caller-local variables named `direct_wt`, `direct_rd_mod_wt`, `direct_poll`, `init_table`, and `table_size`; misuse leads to compile errors or corrupted tables. Bitfield layout in C structs is compiler/ABI-sensitive but is treated as a firmware ABI here. The macros do not append an end command.

## Test/Build Signals
Build signals include successful compilation of callers using the required local variable names. Runtime signals include MMSCH firmware accepting the generated table and media engines reporting initialized status through the table header fields.
