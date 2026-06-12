# Research: sources/linux/arch/mips/fw/cfe/cfe_api_int.h

## Purpose
Declares architecture-specific constants, macros, inline helpers, and interfaces used by MIPS platform code.

## Important APIs/Data Structures
Key structs/enums/typedefs: xiocb_buffer, xiocb_inpstat, xiocb_envbuf, xiocb_cpuctl, xiocb_time, xiocb_exitstat, xiocb_meminfo, xiocb_fwinfo, cfe_xiocb, cfe_xptr_t.
Important macros/constants: CFE_API_INT_H, CFE_CMD_FW_GETINFO, CFE_CMD_FW_RESTART, CFE_CMD_FW_BOOT, CFE_CMD_FW_CPUCTL, CFE_CMD_FW_GETTIME, CFE_CMD_FW_MEMENUM, CFE_CMD_FW_FLUSHCACHE, CFE_CMD_DEV_GETHANDLE, CFE_CMD_DEV_ENUM, CFE_CMD_DEV_OPEN, CFE_CMD_DEV_INPSTAT.

## Control Flow
There is no runtime control path inside the header itself; instead, callers include it to inline address calculations, feature tests, barrier sequences, or register definitions at compile time.
The effective flow is driven by preprocessor conditionals around macros such as CFE_API_INT_H, CFE_CMD_FW_GETINFO, CFE_CMD_FW_RESTART, CFE_CMD_FW_BOOT, CFE_CMD_FW_CPUCTL, CFE_CMD_FW_GETTIME, CFE_CMD_FW_MEMENUM, CFE_CMD_FW_FLUSHCACHE.

## Dependencies
This file has no C include list of its own; its dependencies are implicit in the kbuild, assembler-preprocessor, or FIT tooling stage that consumes it.
CFE-facing logic depends on the IOCB layout and command constants defined in `cfe_api_int.h`, plus the public declarations in `asm/fw/cfe/cfe_api.h`.

## Integration Points
This file integrates with Broadcom CFE boot flows; other MIPS startup code can call these wrappers once `cfe_init()` has registered the firmware entry point.

## Risks
Most risk lies in architectural coupling: callers assume these macros, constants, or wrapper contracts are exact, so small ABI changes can have wide fallout.

## Test/Build Signals
There are no self-contained tests in this file; the main validation signal is successful configuration, preprocessing, and kernel or image build for the affected MIPS targets.
Breakage typically appears as compile errors, inline asm constraint failures, or subtle runtime regressions in code paths that include this header.
