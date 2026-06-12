# Research: sources/linux/arch/mips/include/asm/sgiarcs.h

## Purpose
This header is the raw SGI ARCS firmware contract. It defines firmware error codes, device-tree component types, memory descriptors, file metadata, ROM vector layout, parameter blocks, and calling macros for invoking ARC/ARCS firmware functions from either 32-bit or 64-bit kernels.

## Important APIs/Data Structures
Important structures include `linux_component`, `linux_mdesc`, `linux_tinfo`, `linux_vdirent`, `linux_finfo`, `linux_romvec`, `SYSTEM_PARAMETER_BLOCK`, `sgi_partition`, `sgi_bootblock`, `sgi_bparm_block`, `sgi_bsector`, and `linux_smonblock`. Important macros include `PROMBLOCK`, `ROMVECTOR`, the firmware error constants, and the `ARC_CALL0` through `ARC_CALL5` families used to invoke firmware entry points.

## Control Flow
The central control flow is the firmware-call path. Code locates the system parameter block at a fixed address, derives `romvec`, and calls firmware functions via `ARC_CALLn` macros. The macros either call directly when kernel and firmware ABIs match or route through `call_o32()` and a dedicated `O32_STK` trampoline stack when a 64-bit kernel must invoke 32-bit firmware.

## Dependencies
Dependencies include `linux/kernel.h`, `asm/types.h`, and `asm/fw/arc/types.h`. The mixed-ABI call path also depends on `call_o32()` and the external `o32_stk` buffer.

## Integration Points
This header underpins SGI firmware discovery, file access, environment variables, memory probing, and interactive/debug modes. `sgialib.h` builds on top of it, but this file contains the authoritative type and vector definitions.

## Risks
The biggest risks are ABI and firmware-layout correctness. The fixed `PROMBLOCK` address, hand-built function-pointer casts, and 32/64-bit cross-calling machinery are all low-level and unforgiving. A mismatch here can fail before normal kernel diagnostics are available.

## Test/Build Signals
Build signals include successful compilation for both direct-call and `call_o32()` paths. Runtime signals would include valid system parameter block access, successful firmware calls through `romvec`, and correct memory/file/environment interactions during ARCS-based boot.
