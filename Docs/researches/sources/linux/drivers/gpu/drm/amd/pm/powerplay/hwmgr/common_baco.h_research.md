# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/common_baco.h

## Purpose

`common_baco.h` defines the command language and public interpreter prototypes for table-driven BACO register programming.

## Important APIs/data structures

- `enum baco_cmd_type` enumerates write, read-modify-write, wait, millisecond delay, and microsecond delay commands.
- `struct baco_cmd_entry` describes a direct-register command with offset, mask, shift, timeout, and value fields.
- `struct soc15_baco_cmd_entry` adds `hwip`, `inst`, and `seg` address components for SOC15 register offset lookup.
- `baco_program_registers()` and `soc15_baco_program_registers()` execute command arrays.

## Control flow

The header defines only data structures and function prototypes. Command arrays in chip-specific BACO files are consumed sequentially by the implementations in `common_baco.c`.

## Dependencies

It includes `hwmgr.h` to expose `struct pp_hwmgr` and related AMDGPU powerplay context. The concrete command semantics depend on `common_baco.c` and AMDGPU MMIO accessors.

## Integration points

All chip-specific BACO implementations share this header to express hardware entry/exit sequences declaratively. It lets backend files provide register data while sharing one interpreter.

## Risks

The include guard is named `__COMMON_BOCO_H__`, which differs from the file name but still works as a unique guard. Table authors must understand that fields mean different things for different commands; for example, delay commands use `timeout`, while write commands use `reg_offset`, `shift`, and `val`.

## Test/build signals

Compilation of every BACO implementation that includes this header is the primary signal. Runtime confidence comes from successful execution of command arrays on supported ASICs and absence of invalid-command warnings.
