# Research: sources/linux/drivers/clk/pxa/clk-pxa3xx.c

## Purpose
This file implements the legacy clock setup for the Marvell PXA3xx family. It builds fixed-rate roots, derived core and bus clocks, and CKEN-gated peripheral clocks, then exposes them to non-DT and DT consumers during early boot.

## Important APIs/Data Structures
- `pxa3xx_get_clk_frequency_khz()` reads registered clocks by name and reports current core, run, turbo, and bus rates.
- `pxa3xx_clk_update_accr()` updates `ACCR`, optionally writes coprocessor `XCLKCFG`, and waits for `ACSR` to reflect the change.
- `pxa3xx_clocks_init()` is the main initializer; it stores the MMIO base, registers base clocks, registers dummy clocks, and loads the SoC-specific CKEN tables.
- `pxa3xx_dt_clocks_init()` is the DT entry point registered by `CLK_OF_DECLARE`.
- Static tables such as `pxa3xx_clocks`, `pxa300_310_clocks`, `pxa320_clocks`, and `pxa93x_clocks` describe peripheral gate clocks.
- Rate helpers such as `clk_pxa3xx_ac97_get_rate()`, `clk_pxa3xx_smemc_get_rate()`, `clk_pxa3xx_system_bus_get_rate()`, `clk_pxa3xx_run_get_rate()`, and `clk_pxa3xx_cpll_get_rate()` decode hardware registers directly.

## Control Flow
`pxa3xx_clocks_init()` first captures `regs` in the global `clk_regs`, then calls `pxa3xx_base_clocks_init()` to register oscillator roots, fixed-factor PLL outputs, the core clock chain, system bus, AC97, SMEMC, and a gate for `CLK_POUT`. It then calls `pxa3xx_dummy_clocks_init()` to install compatibility aliases. After the common tables are registered with `clk_pxa_cken_init()`, it selects one additional CKEN table based on `cpu_is_pxa320()`, `cpu_is_pxa300()`, `cpu_is_pxa310()`, or the fallback `pxa93x` case. In DT mode, `pxa3xx_dt_clocks_init()` hardcodes the MMIO mappings, invokes the same initializer, then calls `clk_pxa_dt_common_init(np)`.

## Dependencies
- Linux clock core headers: `clk-provider.h`, `clkdev.h`, and `linux/clk/pxa.h`.
- PXA-specific helpers: `linux/soc/pxa/cpu.h`, `linux/soc/pxa/smemc.h`, and local `clk-pxa.h`.
- DT binding constants from `dt-bindings/clock/pxa-clock.h`.
- Runtime dependencies on `clk_pxa_cken_init()`, `clkdev_pxa_register()`, and `pxa3xx_smemc_get_memclkdiv()`.

## Integration Points
- Registers named clocks such as `core`, `run`, `cpll`, `system_bus`, `ac97`, and `smemc` for other PXA code.
- Registers device/connection mappings for UART, I2C, USB, MMC, LCD, keypad, SSP, AC97, camera, PCMCIA, GPIO, NAND, and GCU devices.
- The DT integration is limited to `compatible = "marvell,pxa300-clocks"` through `CLK_OF_DECLARE`.

## Risks
- `clk_regs` is global state, so the implementation assumes a single active PXA3xx clock register block.
- `pxa3xx_dt_clocks_init()` hardcodes physical addresses with `ioremap()` and does not visibly handle mapping failure.
- Several rate calculations read raw register fields and coprocessor state directly; any mismatch with hardware documentation affects all downstream clock consumers.
- `clk_pxa3xx_cpll_get_rate()` still logs with `pr_info("RJK: ...")`, which looks like leftover debug noise in normal boot logs.

## Test/Build Signals
- Built as part of the PXA clock code rather than as a standalone platform driver or module.
- The only explicit DT hook is `CLK_OF_DECLARE`, which signals early-boot initialization expectations.
- No test code or self-checks are present; validation is primarily whether dependent devices can acquire and use the registered clocks during boot.
