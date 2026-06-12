# Research: sources/linux/arch/mips/include/asm/yamon-dt.h

## Purpose
Declares helpers that translate YAMON firmware information into device-tree content, especially command line, memory regions, and serial configuration. It is a narrow firmware-to-kernel adaptation layer.

## Important APIs/Data Structures
Callable surface: `yamon_dt_append_cmdline`, `yamon_dt_append_memory`, `yamon_dt_serial_config`. Key structs: `struct yamon_mem_region`. Prominent macros/constants: `__MIPS_ASM_YAMON_DT_H__`.

## Control Flow
Runtime flow is in the helper implementations that append firmware-derived data into an FDT or related boot structures.

## Dependencies
Direct dependencies: `linux/types.h`. These includes show whether the header is binding to generic kernel helpers, other MIPS arch contracts, or exported uapi definitions.

## Integration Points
Used during early boot on YAMON-based MIPS platforms before the final device tree is handed to the kernel proper.

## Risks
Early-boot data translation bugs misdescribe memory or console setup and can prevent normal boot entirely.

## Test/Build Signals
Extern or inline entry points exposed here include `yamon_dt_append_cmdline`, `yamon_dt_append_memory`, `yamon_dt_serial_config`.
