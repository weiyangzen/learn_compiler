# Research: sources/linux/arch/sh/kernel/cpu/sh4a/setup-sh7724.c

## Purpose
Serves as the central SH7724 platform description: two DMA engines, multiple serial ports, RTC, I2C, media/UIO accelerators, timers, early devices, interrupt-controller layout, L2 cache enabling, and suspend/resume preservation for reset-standby mode.

## Important APIs/Data Structures
- `sh7724_dmae_slaves[]`, `sh7724_dmae_channels[]`, `dma_platform_data`, and the two DMA platform devices describe both DMAC instances.
- Device tables cover `scif0-5`, RTC, `iic0-1`, VPU, `veu0-1`, `beu0-1`, JPU, `spu0-1`, CMT, `tmu0-1`, and DMA controllers.
- `sh7724_devices[]` / `sh7724_early_devices[]` manage late and early registration.
- `l2_cache_init()` enables L2 caching through `RAMCR`.
- `sh7724_rstandby_state` plus the pre/post sleep notifier callbacks preserve BSC, INTC, watchdog, and CPG state across `SUSP_SH_RSTANDBY`.

## Control Flow
`plat_early_device_setup()` publishes the early serial/timer subset. `sh7724_devices_setup()` sizes the large media buffers and registers the main device array. `plat_irq_setup()` registers the interrupt controller, while `sh7724_sleep_setup()` adds two notifier blocks to the SH mobile pre/post sleep chains. During reset-standby suspend, the pre-sleep notifier snapshots controller and bus state; the post-sleep notifier restores those registers after resume.

## Dependencies
Depends on SH DMA, serial, timer, interrupt, UIO, notifier, suspend, and cache infrastructure. The sleep logic also relies on `sh_mobile_pre_sleep_notifier_list` and `sh_mobile_post_sleep_notifier_list`.

## Integration Points
Integrates with many subsystem drivers through static platform devices, with the SH INTC core through `intc_desc`, and with the SH mobile suspend framework through the sleep notifiers. The suspend path is the distinctive integration point compared with the other setup files in this group.

## Risks
The suspend state-save block is large and register-specific, so omissions or ordering mistakes could cause reset-standby resume failures that are difficult to debug. The platform file also centralizes resource maps for many peripherals, meaning a single stale constant can break probe, DMA routing, or interrupt handling.

## Test/Build Signals
Build signal is successful SH7724 platform compilation with suspend support. Runtime signals include successful early device bring-up, working DMA/media peripherals, correct interrupts, stable L2 enablement, and successful suspend/resume through reset-standby with restored peripheral state.
