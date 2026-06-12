# Research: sources/linux/arch/powerpc/include/asm/vas.h

## Purpose
Virtual Accelerator Switch interface for opening, configuring, and accounting PowerPC VAS send/receive windows. The header comment frames it as Min and max FIFO sizes are based on Version 1.05 Section 3.1.4.25 (Local FIFO Size Register) of the VAS workbook Threshold Control Mode: Have paste operation fail if the number of.

## Important APIs/Data Structures
Key callable entry points include `u64`, `int`, `put_vas_user_win_ref`, `put_pid`, `vas_user_win_add_mm_context`, `mm_context_add_vas_window`, `instruction`, `chip_to_vas_id`. Important data structures or enums include `vas_user_win_ref`, `pid`, `mm_struct`, `mutex`, `vm_area_struct`, `vas_window`, `dentry`, `vas_user_win_ops`. Important compile-time constants/macros include `_ASM_POWERPC_VAS_H`, `VAS_RX_FIFO_SIZE_MIN`, `VAS_RX_FIFO_SIZE_MAX`, `VAS_THRESH_DISABLED`, `VAS_THRESH_FIFO_GT_HALF_FULL`, `VAS_THRESH_FIFO_GT_QTR_FULL`, `VAS_THRESH_FIFO_GT_EIGHTH_FULL`, `VAS_WIN_ACTIVE`. Its direct include surface ties it to `linux/sched/mm.h`, `linux/mmu_context.h`, `asm/icswx.h`, `uapi/asm/vas-api.h`.

## Control Flow
This header is mostly declarative, so control flow lives in its consumers. They include the file, call helpers such as `u64`, `int`, `put_vas_user_win_ref`, `put_pid`, `vas_user_win_add_mm_context`, `mm_context_add_vas_window`, and use the macros and layouts here to decide the next low-level architecture step.

## Dependencies
Direct include dependencies are `linux/sched/mm.h`, `linux/mmu_context.h`, `asm/icswx.h`, `uapi/asm/vas-api.h`. Conditional compilation is visibly shaped by `CONFIG_PPC_POWERNV`, `CONFIG_PPC_PSERIES`.

## Integration Points
The visible integration points are the out-of-line helpers declared here, especially `u64`, `int`, `put_vas_user_win_ref`, `put_pid`, `vas_user_win_add_mm_context`, plus the subsystems that include this header for constants or layout definitions.

## Risks
Because this is a low-level architecture header, small declaration mistakes can miscompile distant consumers or break runtime behavior far from the edit site.

## Test/Build Signals
The first build signal is whether the relevant configuration gates become active: `CONFIG_PPC_POWERNV`, `CONFIG_PPC_PSERIES`. The declared helpers most likely to show up in symbol maps, stack traces, or link failures are `u64`, `int`, `put_vas_user_win_ref`, `put_pid`.
