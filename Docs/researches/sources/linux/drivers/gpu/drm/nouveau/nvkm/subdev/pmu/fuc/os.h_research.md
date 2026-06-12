# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/pmu/fuc/os.h

## Purpose
Defines PMU firmware OS process identifiers, kernel/MEMX/I2C message IDs, MEMX opcodes, and I2C message bitfield positions shared between host driver and PMU firmware protocols.

## Important APIs/Data Structures
Important constants include `PROC_KERN`, `PROC_IDLE`, `PROC_HOST`, `PROC_MEMX`, `PROC_PERF`, `PROC_I2C_`, `PROC_TEST`, `KMSG_*`, `MEMX_*`, and `I2C__MSG_*` field macros.

## Control Flow
No runtime control flow. The macros are used when constructing or interpreting PMU messages and scripts.

## Dependencies
No external includes besides its guard. Bitfield macros assume callers use compatible field-pack/extract helpers.

## Integration Points
Used by PMU/MEMX/I2C messaging code to keep host messages aligned with firmware expectations.

## Risks
Changing constants breaks ABI with embedded firmware. The colon-form bitfield macros are not standard values by themselves and require compatible macro consumers.

## Test/Build Signals
Build signal is successful preprocessing in PMU messaging code. Runtime signals include PMU MEMX script execution and I2C read/write message handling.
