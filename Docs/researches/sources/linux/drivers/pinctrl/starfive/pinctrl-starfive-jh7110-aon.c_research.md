# Research: sources/linux/drivers/pinctrl/starfive/pinctrl-starfive-jh7110-aon.c

## Purpose
This file provides the Always-On controller instance data for the StarFive JH7110 pinctrl core. It describes AON pads, register offsets, GPIO/IRQ limits, and SoC callbacks used by the shared JH7110 implementation.

## Important APIs/Data Structures
`jh7110_aon_pins[]` lists 20 AON-domain pads, including `TESTEN`, `RGPIO0` through `RGPIO3`, reset, and GMAC0 pins. `JH7110_AON_NGPIO` limits GPIO functionality to 4 RGPIO lines. `jh7110_aon_irq_reg` supplies the shared core with interrupt register bases. `jh7110_aon_pinctrl_info` is the instance descriptor passed through OF match `.data`.

Callbacks implement instance-specific behavior: `jh7110_aon_set_one_pin_mux()`, `jh7110_aon_get_padcfg_base()`, `jh7110_aon_irq_handler()`, and `jh7110_aon_init_hw()`.

## Control Flow
The platform driver binds to `starfive,jh7110-aon-pinctrl` and uses the shared `jh7110_pinctrl_probe()`. During core probe, match data provides the AON pin table, register masks, GPIO count, IRQ register layout, save/restore register count, and callbacks.

For muxing, AON only calls `jh7110_set_gpiomux()` when the target pin is one of the 4 GPIOs and function selector is 0. Pad configuration is available only for pins before `PAD_GMAC0_MDC`, using `JH7110_AON_GPO_PDA_0_5_CFG`. IRQ handling reads the masked interrupt status register and dispatches set bits up to `JH7110_AON_NGPIO`.

## Dependencies
This file depends on the shared JH7110 header/core and the JH7110 DT binding pin numbers. It uses Linux GPIO, interrupt, pinctrl, platform, module, and PM infrastructure. Runtime register access is performed by the shared core using the offsets and masks defined here.

## Integration Points
The file integrates with `pinctrl-starfive-jh7110.c` through `struct jh7110_pinctrl_soc_info`. Its platform driver also attaches `jh7110_pinctrl_pm_ops`, so shared register save/restore is used for suspend and resume.

## Risks
GPIO support covers only four lines even though the pin table has 20 pads. Mux requests for non-GPIO pins rely on function encoding and callback behavior; AON ignores nonzero functions other than returning success. The AON raw and masked status registers are both defined at `0x28`, so any hardware distinction would not be represented here. Padconf base returns `-1` for GMAC pins, causing shared pinconf operations to become no-ops for those pins.

## Test/Build Signals
Build requires the AON instance plus the shared JH7110 core. Runtime signals are successful binding to `starfive,jh7110-aon-pinctrl`, registration of 4 GPIOs, interrupt dispatch for RGPIO0-3, and PM restore of `JH7110_AON_REGS_NUM` registers. Tests should include GPIO direction/value, bias/input-enable on supported AON pads, and all GPIO IRQ trigger modes.
