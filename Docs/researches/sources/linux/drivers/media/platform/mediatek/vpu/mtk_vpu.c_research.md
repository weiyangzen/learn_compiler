# Research: sources/linux/drivers/media/platform/mediatek/vpu/mtk_vpu.c

## Purpose

This file implements the MediaTek MT8173 VPU platform driver and exported firmware transport services. It loads VPU program/data firmware, manages TCM and extended memory, implements IPI registration and send/ack handling, exposes capability and DM-address mapping helpers, handles watchdog reset callbacks, provides debugfs status, and supports suspend/resume.

## Important APIs/Data Structures

- `struct mtk_vpu` is the device state: extended program/data memory, TCM/config registers, firmware run state, watchdog workqueue, IPI descriptors, shared send/receive buffers, clock, firmware-loaded flag, 4GB mode flag, mutex, watchdog refcount, and ack wait state.
- `vpu_ipi_register()` registers an IPI handler by id.
- `vpu_ipi_send()` writes a message into DTCM shared memory, interrupts the VPU, waits for acknowledgement, and manages VPU clock/watchdog enablement.
- `vpu_load_firmware()` loads program and data firmware into TCM/extended memory and waits for `IPI_VPU_INIT`.
- `vpu_mapping_dm_addr()` maps firmware data-memory addresses into AP virtual addresses.
- `vpu_wdt_reg_handler()` registers reset callbacks for VPU watchdog events.
- `vpu_get_vdec_hw_capa()` and `vpu_get_venc_hw_capa()` expose firmware-reported capabilities.

## Control Flow

- Probe maps TCM and config resources, gets and prepares the main clock, creates the watchdog workqueue, initializes IPI shared buffers, registers the init IPI handler, configures TCM size and 4GB mode, allocates extended data/program memory, initializes wait queues, requests IRQ, then disables the clock.
- Firmware load enables the clock, downloads program and data firmware from new or legacy paths, sets `fw_loaded`, releases reset, and waits for the firmware init IPI to populate version and capabilities.
- IPI send enables the clock/watchdog, waits for the previous host-to-VPU command to clear, writes the shared payload, signals `HOST_TO_VPU`, waits on `ack_wq`, then disables the clock/watchdog.
- IRQ handling enables the clock, checks `VPU_TO_HOST`; normal IPC dispatches through the registered handler table and wakes ack waiters, while non-IPC interrupts queue watchdog reset work.
- Watchdog reset asserts reset, clears `fw_loaded`, disables the clock, then invokes registered reset callbacks.
- Suspend waits for VPU idle and disables timer interrupt; resume prepares/enables the clock and reenables timer interrupt.

## Dependencies

- Linux platform, OF, reserved memory, firmware loader, DMA coherent allocation, clock, IRQ, debugfs, module, and PM infrastructure.
- Public VPU API definitions from `mtk_vpu.h`.
- Firmware files `mediatek/mt8173/vpu_p.bin`, `mediatek/mt8173/vpu_d.bin`, or legacy `vpu_p.bin` and `vpu_d.bin`.

## Integration Points

- Codec drivers obtain the VPU platform device via `vpu_get_plat_device()`, register IPI callbacks, load firmware, send messages, map firmware DM memory, and query capabilities.
- The IPI shared-buffer format is a small `share_obj` in VPU DTCM.
- Debugfs file `mtk_vpu` reports running state, firmware version, PC, WDT, host/VPU interrupt registers, stack pointer, return address, and idle state.
- Watchdog reset callbacks allow codec clients to recover or invalidate firmware-dependent state.

## Risks

- The source snapshot contains duplicated `if (ret)` and duplicated error-log lines in clock/probe paths, which are compile/style risk indicators.
- IPI send holds `vpu_mutex` while polling `HOST_TO_VPU`; timeout handling must unlock and disable clocks exactly once.
- `vpu_mapping_dm_addr()` returns `ERR_PTR(-EINVAL)` for invalid addresses but normal pointers otherwise; callers must not treat all non-null values as valid.
- Firmware size and memory limits are hard-coded; oversized firmware fails with `-EFBIG`.
- 4GB mode depends on reserved memory initialization but continues with dynamic allocation if reserved memory setup fails.
- Watchdog reset clears `fw_loaded`, so clients must be prepared to reload firmware after reset.

## Test/Build Signals

- Probe should map resources, allocate extended memory, request IRQ, and expose debugfs when enabled.
- Firmware-load tests should verify fallback from new to legacy firmware names, init timeout handling, and capability population.
- IPI tests should cover successful send/ack, invalid IDs, oversized messages, VPU-not-running, and timeout status dumps.
- Suspend/resume tests should confirm idle wait behavior and timer interrupt restoration.
