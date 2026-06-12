# Research: sources/linux/arch/arm/mach-pxa/pxa27x.c

## Purpose
- PXA27x SoC support file. It extends the common PXA layer with Bulverde-specific power management, IRQ wake routing, AC97 reset workarounds, I/O mappings, and device-registration tables.

## Important APIs/Data Structures
- Prominent symbols in this file include `pxa27x_clear_otgph`, `pxa27x_configure_ac97reset`, `pxa27x_cpu_pm_save`, `pxa27x_cpu_pm_restore`, `pxa27x_cpu_pm_enter`, `pxa_cpu_standby`, `pxa27x_cpu_pm_valid`, `pxa27x_cpu_pm_prepare`, `pxa27x_cpu_pm_finish`, `pxa27x_init_pm`.
- The file relies heavily on `struct platform_device`/`struct resource` descriptions, which are the legacy mechanism for handing MMIO, IRQ, and board data into subsystem drivers.
- `struct pxa_cpu_pm_fns` is the key control structure for suspend: it supplies callbacks for validation, save/restore, entry, prepare, and finish steps.

## Control Flow
- Runtime behavior is centered on `pxa27x_clear_otgph()`, `pxa27x_configure_ac97reset()`, `pxa27x_cpu_pm_save()`, `pxa27x_cpu_pm_restore()`, `pxa27x_cpu_pm_enter()`, `pxa27x_cpu_pm_valid()`.
- Power-management control flow branches on `suspend_state_t`, with standby and suspend-to-RAM paths programming different register state before calling `cpu_suspend()` or a standby helper.
- Device-related control flow is mostly front-loaded during machine init: static resource tables are populated, then registered with the platform bus so subsystem drivers can probe later.
- Build-time/boot-time handoff points present here include irqchip registration, postcore initcall, core initcall, exported GPL symbol, exported symbol.

## Dependencies
- Local dependencies visible in this file are `irqs.h`, `pxa27x.h`, `reset.h`, `pm.h`, `addr-map.h`, `smemc.h`, `generic.h`, `devices.h`.
- External dependencies are mostly Linux core headers for `linux/dmaengine.h`, `linux/dma/pxa-dma.h`, `linux/gpio.h`, `linux/gpio-pxa.h`, `linux/module.h`, `linux/kernel.h`, `linux/init.h`, `linux/irqchip.h`.

## Integration Points
- It participates in early interrupt bring-up through `IRQCHIP_DECLARE`, so OF interrupt-controller discovery can call into this file before normal driver probing.
- Some helpers are exported, so other legacy machine objects or drivers can call into this file without direct linkage to a single board file.
- The main subsystem touch points are platform-bus registrations: the static devices and resources defined here are consumed later by RTC, MMC, UART, USB, framebuffer, NAND, RNG, or audio drivers.
- Suspend/resume integration uses syscore hooks, which means this code runs outside normal device-driver ordering and must preserve hardware state itself.

## Risks
- Suspend paths manipulate reset and wakeup registers directly. Bugs here can strand the board in low power, corrupt restored state, or leave wakeup sources misprogrammed.
- This is legacy board-file infrastructure based on static platform data. It is brittle compared with DT-driven probing because resources and policy are duplicated in code rather than described externally.

## Test/Build Signals
- Observable build/boot signal comes from the early hook points in this file: irqchip registration, postcore initcall, core initcall, exported GPL symbol, exported symbol.
- Another signal is successful platform-device registration and later probe by the corresponding subsystem drivers.
- IRQ support is validated when the kernel can install the low-level handler and service on-chip interrupts without spurious failures.
- PM-related code is only really exercised by suspend/resume tests; a plain build confirms linkage, not correctness of low-power entry.
