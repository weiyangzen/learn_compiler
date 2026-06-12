# Research: sources/linux/drivers/media/platform/samsung/exynos4-is/fimc-is.c

## Purpose
This file is the main Exynos4x12 FIMC-IS platform driver. It manages clocks, firmware loading, coherent firmware/shared memory, Cortex-A5 power control, firmware mailbox interrupts, sensor/setfile initialization, debugfs firmware logs, runtime PM, and module registration.

## Important APIs/data structures
Important public functions are `fimc_is_cpu_set_power()`, `fimc_is_wait_event()`, `fimc_is_start_firmware()`, and `fimc_is_hw_initialize()`. Core state is `struct fimc_is`, with firmware memory in `struct fimc_is_memory`, firmware metadata in `struct fimc_is_firmware`, sensor entries, setfile state, mailbox command structs, shared parameter pointers, and state bits such as `IS_ST_A5_PWR_ON`, `IS_ST_SETFILE_LOADED`, and `IS_ST_INIT_DONE`.

## Control flow
Module init registers the ISP I2C platform driver, then the main FIMC-IS platform driver. Probe maps MCUCTL and PMU registers, parses IRQ, gets clocks, requests the IRQ, enables runtime PM, sets DMA segment limits, populates child devices, registers ISP/sensor subdevs, creates debugfs, and asynchronously requests firmware. Firmware load validates size, allocates a fixed coherent memory region, copies firmware, extracts version strings, initializes shared chip data, and keeps the firmware handle for later restarts. Runtime initialization powers the A5, waits for firmware boot, opens the sensor, obtains and loads setfile data, verifies magic, streams off, initializes all scenarios, and submits parameters.

## Dependencies
It depends on platform/OF/IRQ/address, firmware loader, runtime PM, clocks, DMA-contiguous vb2, debugfs, FIMC media device helpers, FIMC-IS command/error/I2C/parameter/register/sensor headers, and ISP subdev code from sibling files.

## Integration points
The driver binds `samsung,exynos4212-fimc-is`, registers child ISP entities, calls into `fimc-is-regs.c` for mailbox commands, `fimc-is-param.c` for parameter setup, and `fimc-is-i2c.c` for the firmware-owned I2C adapter. Interrupt handling also dispatches ISP frame-done events to the ISP subdev layer.

## Risks
Firmware and setfile availability are mandatory. Memory alignment is strict: the coherent base must satisfy `FIMC_IS_FW_ADDR_MASK`. Many operations wait on interrupt-set bits, so firmware or IRQ failure causes timeouts. System suspend is intentionally incomplete and rejects suspend while A5 is powered. The code keeps the firmware object around by design for restarts.

## Test/build signals
Build signals include all FIMC-IS composite objects linking. Runtime signals include successful clock enable, firmware request/load log, A5 power-on reply, setfile load, magic-number validation, initial parameter completion for all scenarios, debugfs `fimc_is/fw_log`, and clean remove path releasing IRQ, firmware, clocks, debugfs, and coherent memory.
