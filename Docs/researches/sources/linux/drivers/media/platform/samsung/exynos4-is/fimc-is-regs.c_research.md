# Research: sources/linux/drivers/media/platform/samsung/exynos4-is/fimc-is-regs.c

## Purpose
This file implements the FIMC-IS mailbox/register command layer. It writes host-to-firmware commands into MCUCTL ISSR registers, triggers interrupts to the firmware CPU, reads firmware reply arguments, and provides blocking interface helpers for parameter submission and mode changes.

## Important APIs/data structures
Important functions include `fimc_is_fw_clear_irq1()`, `fimc_is_fw_clear_irq2()`, `fimc_is_hw_set_intgr0_gd0()`, `fimc_is_hw_wait_intmsr0_intmsd0()`, `fimc_is_hw_set_param()`, `fimc_is_hw_get_params()`, `fimc_is_hw_set_isp_buf_mask()`, `fimc_is_hw_set_sensor_num()`, `fimc_is_hw_close_sensor()`, `fimc_is_hw_get_setfile_addr()`, `fimc_is_hw_load_setfile()`, `fimc_is_hw_change_mode()`, `fimc_is_hw_stream_on()`, `fimc_is_hw_stream_off()`, `fimc_is_hw_subip_power_off()`, `fimc_is_itf_s_param()`, and `fimc_is_itf_mode_change()`.

## Control flow
Most command functions wait for firmware interrupt mailbox readiness, write a command and arguments into `MCUCTL_REG_ISSR(n)`, and call `fimc_is_hw_set_intgr0_gd0()` to signal the firmware. Parameter submission optionally updates shared memory, applies a memory barrier, clears `IS_ST_BLOCK_CMD_CLEARED`, sends `HIC_SET_PARAMETER`, and waits for the interrupt handler to set the completion bit. Mode change similarly sends one of the scenario commands and waits for `IS_ST_CHANGE_MODE`.

## Dependencies
It depends on FIMC-IS core MMIO accessors, command constants, register offsets, parameter pending-count helpers, sensor definitions, delays, and wait-event state bits.

## Integration points
`fimc-is.c` uses this layer for firmware initialization, setfile loading, stream control, and interrupt reply parsing. `fimc-is-param.c` prepares the parameter data that `fimc_is_hw_set_param()` advertises to firmware.

## Risks
Readiness polling uses a fixed microsecond loop and returns timeout warnings if firmware does not clear the mailbox. `fimc_is_hw_set_isp_buf_mask()` rejects masks with only one bit set but otherwise only logs if a previous mask remains. All command argument positions are firmware ABI; mistakes can hang initialization or mode changes.

## Test/build signals
Runtime signals include successful firmware boot handshake, sensor count reply, setfile address/load replies, `HIC_SET_PARAMETER` completion, stream-on/off replies, and no mailbox wait timeouts. Build signals include references to all command/register constants resolving.
