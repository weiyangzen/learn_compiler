# Research: sources/linux/drivers/media/platform/qcom/iris/iris_vpu_common.c

## Purpose
This file implements Iris VPU power, interrupt, firmware boot, power-collapse preparation, controller/hardware clock-domain sequencing, and clock-frequency calculation. It is the hardware-control layer behind the Iris `vpu_ops` interface.

## Important APIs/Data Structures
Exported functions include `iris_vpu_boot_firmware()`, `iris_vpu_raise_interrupt()`, `iris_vpu_clear_interrupt()`, `iris_vpu_watchdog()`, `iris_vpu_prepare_pc()`, `iris_vpu_power_on()`, `iris_vpu_power_off()`, and version-specific controller helpers for VPU35/VPU4x. The functions operate on `struct iris_core`, `struct iris_inst`, platform `vpu_ops`, power-domain tables, clocks, resets, HFI queues, SFR memory, and firmware capability fields.

## Control Flow
Power-on votes interconnect bandwidth, enables controller power/clocks, enables hardware power/clocks, sets an OPP rate, programs preset registers, unmasks interrupts, clears `intr_status`, and enables IRQs. Firmware boot writes UC region, SFR, queue-table registers, asserts `CTRL_INIT`, polls `CTRL_STATUS`, and enables host-to-Xtensa interrupts. Power-off attempts power-collapse handshakes, disables clocks/domains, drops OPP and interconnect votes, and disables IRQs unless a watchdog path is active.

## Dependencies
The file depends on Linux MMIO helpers, polling, OPP, reset control, PM domains, Iris core/instance definitions, HFI queue layout, and register offsets from `iris_vpu_register_defines.h`.

## Integration Points
Platform data supplies version-specific `vpu_ops` and preset-register hooks. HFI uses the interrupt raise/clear path. Power management depends on genpd hardware mode and clock/reset naming in platform data.

## Risks
MMIO sequence ordering is fragile. Poll timeout values are short and can cause intermittent boot or collapse failures. Casting DMA addresses to `u32` assumes firmware-visible addresses fit. Error paths generally disable resources but power-off helpers return success even after handshake timeout.

## Test/Build Signals
Build signals include missing Iris core, register, reset, and PM helpers. Runtime signals are firmware boot `-ETIME`, "invalid setting for uc_region", watchdog interrupts, skipped power collapse, LPI handshake timeout, and media session failures after resume.
