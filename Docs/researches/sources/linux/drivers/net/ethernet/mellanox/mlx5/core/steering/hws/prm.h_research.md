# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/prm.h

## Purpose
`prm.h` declares HWS-specific mlx5 PRM constants, enums, and bitfield structures used to program RTC, STC, STE, definer, header-modify pattern, generated WQE, and ASO-related firmware objects.

## Important APIs/Data Structures
- Modify action enums and `enum mlx5_modification_field` identify supported packet/header/register fields for modify-header patterns.
- RTC enums define update mode, access mode, STE format, and reparse mode, with `struct mlx5_ifc_rtc_bits` describing the object layout.
- STC enums and parameter structs describe action types and payloads for table jumps, counters, ASO, modify-header lists, insert/remove header, vport, IPsec, trailer, and related actions.
- `struct mlx5_ifc_definer_bits`, `struct mlx5_ifc_ste_bits`, and create input structs define firmware object creation command payloads.
- Header modify pattern and generated WQE structs define buffers used by command helpers and send-path generation.
- ASO opcode modifiers and flow-table modify bits support ancillary command programming.

## Control Flow
This header has no executable control flow. It supplies fixed layouts consumed by command-building code that sets fields with `MLX5_SET()`/`MLX5_GET()` style macros and sends firmware commands.

## Dependencies
The structures rely on mlx5 IFC bitfield conventions and existing kernel mlx5 command/header definitions. They are included through `internal.h` by command, action, matcher, rule, and pattern/argument code.

## Integration Points
`matcher.c` maps matcher attributes to RTC update/access modes and linear lookup limits. `pat_arg.c` reads modify action types and fields. Action and command code use STC parameter layouts for all HWS action objects. Definer code uses `mlx5_ifc_definer_bits` to create hardware definers.

## Risks
Any field width or enum mismatch with firmware breaks command encoding. Several values are reused or aliased, such as IPv4 protocol and IPv6 next-header modification fields. Header anchor and insert/remove layouts are tightly coupled to action validation in `fs_hws.c` and action creation code. The max header modify pattern size bounds action list construction.

## Test/Build Signals
Compilation validates structure names and fields against users. Runtime signals include successful firmware creation/destruction of RTC, STC, STE, definer, modify-header pattern, and generated WQE objects, plus correct behavior for linear lookup, hash split, reparse modes, and header insert/remove actions.
