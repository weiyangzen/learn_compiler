# Research: sources/linux/arch/mips/loongson64/setup.c

## Purpose
- Hands the chosen Loongson64 device-tree blob to the generic MIPS DT setup path.

## Important APIs/Data Structures
- Global `loongson_fdt_blob` holds either a firmware-supplied or built-in DTB chosen earlier in `env.c`.
- `plat_mem_setup()` simply calls `__dt_setup_arch(loongson_fdt_blob)` when the blob pointer is non-null.

## Control Flow
- This file is deliberately small: once boot code has decided on the DTB, platform memory setup attaches it to the generic OF boot flow.

## Dependencies
- Depends on `loongson_fdt_blob` being set correctly before `plat_mem_setup()` runs.

## Integration Points
- Connects the firmware-decoding and DT-selection work in `env.c` with the rest of the Linux OF discovery path.

## Risks
- If the blob pointer is wrong or not fixed up properly, the kernel boots with an incomplete or invalid hardware description.

## Test/Build Signals
- The main runtime signal is that OF devices and clocks are discoverable after `__dt_setup_arch()`.
