# Research: sources/linux/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_cmd_v5.c

## Purpose
`s5p_mfc_cmd_v5.c` implements the firmware command protocol for MFC v5 hardware. It polls the legacy host-to-RISC command register, writes up to four arguments, and issues sys-init, sleep, wakeup, open-instance, and close-instance commands.

## Important APIs/Data Structures
The core helper is `s5p_mfc_cmd_host2risc_v5()`, which waits for `S5P_FIMV_H2R_CMD_EMPTY`, writes `S5P_FIMV_HOST2RISC_ARG1..4`, and writes `S5P_FIMV_HOST2RISC_CMD`. Backend callbacks include `s5p_mfc_sys_init_cmd_v5()`, `s5p_mfc_sleep_cmd_v5()`, `s5p_mfc_wakeup_cmd_v5()`, `s5p_mfc_open_inst_cmd_v5()`, and `s5p_mfc_close_inst_cmd_v5()`. `s5p_mfc_cmds_v5` exposes these through `struct s5p_mfc_hw_cmds`.

## Control Flow
Open-instance command flow maps `ctx->codec_mode` to v5 firmware codec IDs, fills context offset/size arguments, sets `dev->curr_ctx`, and issues `S5P_FIMV_H2R_CMD_OPEN_INSTANCE`. Close-instance validates that the context is not already free, writes the instance number, and issues `S5P_FIMV_H2R_CMD_CLOSE_INSTANCE`. Firmware lifecycle commands send empty or size-only argument sets and rely on interrupt waiters elsewhere.

## Dependencies
The file depends on `regs-mfc.h` for legacy register and command constants, `s5p_mfc_common.h` for device/context state and MMIO helpers, `s5p_mfc_cmd.h` for argument/vtable types, and `s5p_mfc_debug.h` for diagnostics.

## Integration Points
It is selected by `s5p_mfc_init_hw_cmds()` for non-v6-plus variants. `s5p_mfc_ctrl.c` calls the sys-init/sleep/wakeup/open/close callbacks indirectly during firmware initialization, power management, and instance lifecycle.

## Risks
The busy-wait loop can return `-EIO` if firmware never clears the command register. Codec mapping must match v5 firmware IDs; unsupported codec modes fall back to `S5P_FIMV_CODEC_NONE`, likely causing open-instance failure. Context buffer offsets/sizes must already be allocated and valid before open-instance is called.

## Test/Build Signals
Build signals are clean linkage of the v5 command table. Runtime signals are empty H2R register polling success, `OPEN_INSTANCE_RET` with a valid instance number, clean `CLOSE_INSTANCE_RET`, and no `MFC_BW_TIMEOUT` logs on command issue.
