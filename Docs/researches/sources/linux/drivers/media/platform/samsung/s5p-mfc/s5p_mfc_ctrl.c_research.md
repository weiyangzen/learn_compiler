# Research: sources/linux/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_ctrl.c

## Purpose
`s5p_mfc_ctrl.c` owns firmware memory allocation/loading, hardware reset/init/deinit, sleep/wakeup, and MFC instance open/close lifecycle. It is the control-plane bridge between platform power/clock state, firmware files, hardware command tables, operation callbacks, and per-context instance state.

## Important APIs/Data Structures
Exported functions are `s5p_mfc_alloc_firmware()`, `s5p_mfc_load_firmware()`, `s5p_mfc_release_firmware()`, `s5p_mfc_reset()`, `s5p_mfc_init_hw()`, `s5p_mfc_deinit_hw()`, `s5p_mfc_sleep()`, `s5p_mfc_wakeup()`, `s5p_mfc_open_mfc_inst()`, and `s5p_mfc_close_mfc_inst()`. Important state lives in `dev->fw_buf`, `dev->fw_get_done`, `dev->fw_ver`, `dev->risc_on`, `dev->ctx_buf`, `dev->int_type/int_err/int_cond`, `ctx->state`, and `ctx->inst_no`.

## Control Flow
Firmware allocation sizes `dev->fw_buf` from variant data and allocates a private buffer. Firmware loading tries firmware names from newest slot to oldest, copies the blob into the firmware buffer, and marks `fw_get_done`; v12 deliberately reloads on each run. Hardware init resets the block, programs memory controller base addresses, clears command registers, releases RISC, waits for firmware transfer status, sends SYS_INIT, waits for SYS_INIT return, validates interrupt status, and reads firmware version. Sleep and wakeup issue firmware commands with reset/memory setup around wakeup, with a separate v8-plus wakeup sequence. Instance open allocates instance and decoder temp buffers, schedules hardware, waits for `OPEN_INSTANCE_RET`, and cleans up on failure. Instance close schedules close, waits for `CLOSE_INSTANCE_RET`, then releases codec/instance/decoder buffers.

## Dependencies
The file depends on firmware loader APIs, jiffies/timeouts, MFC command callbacks, operation callbacks, interrupt wait helpers, power/clock helpers, register headers, and private-buffer allocation helpers. It requires clocks to be on before most MMIO and command operations.

## Integration Points
`s5p_mfc.c` calls firmware and hardware init during first open, deinit on last release, reset during watchdog recovery, and sleep/wakeup during system PM. `s5p_mfc_dec.c` calls `s5p_mfc_open_mfc_inst()` during OUTPUT buffer allocation. Command backends and operation backends are consumed through `dev->mfc_cmds` and `dev->mfc_ops`.

## Risks
Firmware lifecycle is hardware-sensitive: missing firmware, oversized firmware, failed transfer, or v12 stale firmware state can prevent initialization. Reset paths differ sharply between v5 and v6-plus, so version checks must be correct. Error paths must release instance/temp buffers in the right order. Clocks can remain enabled if a command wait path returns before clock-off in some failure branches, so PM tests are important.

## Test/Build Signals
Signals include successful firmware request/copy, firmware status interrupt, SYS_INIT return with zero error, firmware version log, suspend/resume sleep/wakeup returns, repeated open/close instance cycles, no bus reset timeout, no MFC reset timeout, and no leaked private buffers after failure injection.
