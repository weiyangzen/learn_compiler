# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-msm.c

## Purpose
This file is the shared Qualcomm TLMM/MSM pinctrl core. SoC-specific files provide `struct msm_pinctrl_soc_data`; this core turns those tables into Linux pinctrl, pinmux, pinconf, GPIO, IRQ, wake IRQ, suspend/resume, and PS_HOLD restart/poweroff behavior.

## Important APIs and Data Structures
- `struct msm_pinctrl` stores device state: pinctrl descriptor, gpiochip, parent IRQ, SCM routing flag, register bases, physical base, SoC data, spinlock, and bitmaps for enabled IRQs, dual-edge IRQs, wake-controller-skipped IRQs, mux-disabled IRQs, and pins first muxed to GPIO.
- `MSM_ACCESSOR` generates register accessors for control, IO, interrupt config, and interrupt status registers. Interrupt target access falls back to `intr_cfg_reg` when `intr_target_reg` is zero.
- `msm_pinctrl_ops`, `msm_pinmux_ops`, and `msm_pinconf_ops` implement the Linux pinctrl, mux, and config callbacks.
- `msm_gpio_template` and `msm_gpio_irq_chip` implement gpiolib and irqchip behavior.
- `msm_pinctrl_probe()` and `msm_pinctrl_dev_pm_ops` are exported for SoC drivers.

## Control Flow
`msm_pinctrl_probe()` allocates state, maps one or more MMIO tiles, optionally configures PS_HOLD handling, obtains the parent IRQ, registers the pinctrl descriptor, adds generic pin functions, initializes GPIO/IRQ support, and stores driver data. Pinmux requests validate GPIO lines, and `msm_pinmux_set_mux()` resolves the requested function slot, masks IRQs when muxing away from GPIO, performs glitch avoidance when first entering output GPIO mode, handles eGPIO ownership, writes the mux bits, and re-enables/acks IRQs when returning to GPIO.

Pinconf reads and writes convert generic pin config parameters to TLMM register fields for pulls, keeper, I2C strong pull-up, drive strength, open drain, output level, input enable, and output enable. GPIO direction/get/set callbacks manipulate the output-enable and IO bits under the raw spinlock. IRQ flow masks/unmasks TLMM status forwarding, configures trigger type and application-processor routing, handles hardware or software both-edge detection, delegates direct wake IRQs to a parent wake controller, and scans enabled GPIO IRQs from the chained parent handler.

## Dependencies
The core depends on Linux pinctrl, pinmux, pinconf, gpiolib, irqchip, OF/device properties, MMIO helpers, reboot/sys-off, PM, qcom SCM, and `linux/soc/qcom/irq.h`. It depends structurally on `pinctrl-msm.h` for the SoC data contract, especially group register offsets and bit positions.

## Integration Points
SoC files call `msm_pinctrl_probe()` from their platform-driver probe wrappers and provide `msm_pinctrl_dev_pm_ops` as driver PM ops. Device-tree integration uses standard pinctrl mappings, optional `gpio-ranges`, optional `gpios` valid-line lists, optional `wakeup-parent`, and SoC compatible strings. The core registers a gpiochip and nested IRQ domain, and it can set `pm_power_off`/restart handling when a SoC exposes a function named `ps_hold`.

## Risks
The core trusts SoC tables for register offsets and bit positions; a bad table can corrupt unrelated TLMM registers. IRQ handling has subtle edge cases: raw status enable must not be toggled incorrectly for edge IRQs, software dual-edge emulation can miss unstable lines, and wake-parent bypass must keep TLMM and parent states coherent. Mux-away IRQ masking relies on non-lazy disable semantics. eGPIO support depends on the SoC's virtual function number matching the group's function slot.

## Test and Build Signals
Build signals are successful compilation of `pinctrl-msm.c` with all exported users and no struct-field mismatches. Runtime signals include successful SoC probe, pinctrl groups/functions visible in debugfs, GPIO request/direction/value operations, pinconf application from device tree, interrupt trigger configuration for edge and level types, wake IRQ operation with `wakeup-parent`, suspend/resume forcing sleep/default pinctrl states, and restart/poweroff via PS_HOLD when available.
