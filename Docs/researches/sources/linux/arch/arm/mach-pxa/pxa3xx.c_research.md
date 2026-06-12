# Research: sources/linux/arch/arm/mach-pxa/pxa3xx.c

## Purpose
- PXA3xx SoC support file. It wires low-power entry, wakeup-source selection, external wake IRQ handling, I/O mappings, and postcore initialization for the Monahans generation.

## Important APIs/Data Structures
- Prominent symbols in this file include `pxa3xx_cpu_standby`, `pxa3xx_cpu_pm_suspend`, `pxa3xx_cpu_pm_enter`, `pxa3xx_cpu_pm_valid`, `pxa3xx_set_wake`, `pxa3xx_init_pm`, `pxa_ack_ext_wakeup`, `pxa_mask_ext_wakeup`, `pxa_unmask_ext_wakeup`, `pxa_set_ext_wakeup_type`.
- The file relies heavily on `struct platform_device`/`struct resource` descriptions, which are the legacy mechanism for handing MMIO, IRQ, and board data into subsystem drivers.
- `struct pxa_cpu_pm_fns` is the key control structure for suspend: it supplies callbacks for validation, save/restore, entry, prepare, and finish steps.

## Control Flow
- Runtime behavior is centered on `pxa3xx_cpu_standby()`, `pxa3xx_cpu_pm_suspend()`, `pxa3xx_cpu_pm_enter()`, `pxa3xx_cpu_pm_valid()`, `pxa3xx_init_pm()`, `pxa3xx_set_wake()`.
- Power-management control flow branches on `suspend_state_t`, with standby and suspend-to-RAM paths programming different register state before calling `cpu_suspend()` or a standby helper.
- Build-time/boot-time handoff points present here include irqchip registration, postcore initcall, core initcall.

## Dependencies
- Local dependencies visible in this file are `pxa3xx-regs.h`, `reset.h`, `pm.h`, `addr-map.h`, `smemc.h`, `irqs.h`, `generic.h`, `devices.h`.
- External dependencies are mostly Linux core headers for `linux/dmaengine.h`, `linux/dma/pxa-dma.h`, `linux/module.h`, `linux/kernel.h`, `linux/init.h`, `linux/gpio-pxa.h`, `linux/pm.h`, `linux/platform_device.h`.

## Integration Points
- It participates in early interrupt bring-up through `IRQCHIP_DECLARE`, so OF interrupt-controller discovery can call into this file before normal driver probing.
- The main subsystem touch points are platform-bus registrations: the static devices and resources defined here are consumed later by RTC, MMC, UART, USB, framebuffer, NAND, RNG, or audio drivers.
- Suspend/resume integration uses syscore hooks, which means this code runs outside normal device-driver ordering and must preserve hardware state itself.

## Risks
- Suspend paths manipulate reset and wakeup registers directly. Bugs here can strand the board in low power, corrupt restored state, or leave wakeup sources misprogrammed.
- This is legacy board-file infrastructure based on static platform data. It is brittle compared with DT-driven probing because resources and policy are duplicated in code rather than described externally.

## Test/Build Signals
- Observable build/boot signal comes from the early hook points in this file: irqchip registration, postcore initcall, core initcall.
- Another signal is successful platform-device registration and later probe by the corresponding subsystem drivers.
- IRQ support is validated when the kernel can install the low-level handler and service on-chip interrupts without spurious failures.
- PM-related code is only really exercised by suspend/resume tests; a plain build confirms linkage, not correctness of low-power entry.
