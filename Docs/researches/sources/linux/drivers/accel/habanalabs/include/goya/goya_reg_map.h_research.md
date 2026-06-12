# Research: sources/linux/drivers/accel/habanalabs/include/goya/goya_reg_map.h

## Purpose
Creates symbolic aliases for PSOC scratchpad and status registers used as the Goya CPU/firmware communication map. It converts generic `mmPSOC_GLOBAL_CONF_*` names into semantically meaningful firmware mailbox names.

## Important APIs/Data Structures
- Queue-related aliases: `mmCPU_PQ_BASE_ADDR_LOW/HIGH`, `mmCPU_EQ_BASE_ADDR_LOW/HIGH`, `mmCPU_CQ_BASE_ADDR_LOW/HIGH`, and associated length or index registers.
- Boot and status aliases: `mmCPU_BOOT_DEV_STS0/1`, `mmCPU_BOOT_ERR0/1`, `mmHW_STATE`, `mmPSOC_GLOBAL_CONF_CPU_BOOT_STATUS`.
- Update and message aliases: `mmUPD_STS`, `mmUPD_CMD`, `mmUPD_PENDING_STS`, `mmPSOC_GLOBAL_CONF_KMD_MSG_TO_CPU`.
- Version and test aliases: `mmFUSE_VER_OFFSET`, `mmPREBOOT_VER_OFFSET`, `mmUBOOT_VER_OFFSET`, `mmRDWR_TEST`, `mmBTL_ID`.

## Control Flow
No executable flow is present. Runtime code uses these aliases when:
1. Programming queue base addresses and lengths.
2. Polling boot state and boot error scratchpads.
3. Exchanging commands or update state with firmware.

## Dependencies
- Assumes the generic `mmPSOC_GLOBAL_CONF_*` register namespace is already defined in other included register headers.
- Consumed by firmware boot, queue setup, and maintenance paths.

## Integration Points
- Firmware bootstrap code can populate PQ/EQ/CQ scratchpads before releasing the embedded CPU.
- Error handling code can decode boot failure state through the aliased scratchpads.
- Update or preload paths can use the update command/status aliases.

## Risks
- These are purely aliases, so incorrect underlying base definitions would propagate silently.
- Queue-address aliases imply paired low/high programming; partial writes would leave firmware with broken addresses.

## Test/Build Signals
- Compile-time value reuse is the main build signal.
- Runtime validation comes from successful CPU boot, queue initialization, and readable boot/error status values.
