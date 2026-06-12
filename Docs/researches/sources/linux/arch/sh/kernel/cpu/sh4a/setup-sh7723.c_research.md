# Research: sources/linux/arch/sh/kernel/cpu/sh4a/setup-sh7723.c

## Purpose
Captures SH7723 SoC bring-up data: serial, media, timer, RTC, USB host, and I2C devices; early-device registration; L2 cache enablement; and the SH7723 interrupt-controller description.

## Important APIs/Data Structures
- The file defines six SCIF/SCIFA-style serial devices, media UIO devices (`vpu`, `veu0`, `veu1`), `cmt`, `tmu0`, `tmu1`, RTC, USB host, and I2C resources.
- `sh7723_devices[]` and `sh7723_early_devices[]` split regular and early platform publication.
- `l2_cache_init()` programs `RAMCR` with `L2_CACHE_ENABLE`.
- `vectors[]`, `groups[]`, `mask_registers[]`, `prio_registers[]`, `sense_registers[]`, `ack_registers[]`, and `intc_desc` define IRQ routing.

## Control Flow
Early boot calls `plat_early_device_setup()` to publish serial and timer devices. `arch_initcall(sh7723_devices_setup)` sizes media memory windows and registers the full device list. `l2_cache_init()` is available to enable the L2 cache explicitly. `plat_irq_setup()` registers the interrupt controller once the architecture interrupt layer is ready.

## Dependencies
Uses platform-device support, SH serial/timer/interrupt frameworks, UIO helpers, the `r8a66597` USB host interface, and cache/MM helpers from `<asm/cacheflush.h>` and `<asm/mmzone.h>`.

## Integration Points
Integrates the platform with `sh-sci`, SH timers, RTC, `r8a66597_hcd`, I2C, UIO media drivers, and the SH INTC subsystem. The cache-init helper is a direct integration point for low-level cache bring-up on SH7723.

## Risks
Resource duplication or vector mistakes would affect many device classes at once because this file is the canonical SH7723 hardware map. `l2_cache_init()` writes `RAMCR` unconditionally, so it assumes the platform and boot stage are ready for L2 enablement when invoked.

## Test/Build Signals
Build signal is successful SH7723 platform compilation. Runtime signals are early serial/timer operation, working USB host and media devices, correct grouped interrupt behavior, and stable execution after L2 cache enablement.
