# Research: sources/linux/drivers/clk/qcom/apcs-msm8996.c

## Purpose
This file provides the early MSM8996 APCS auxiliary clock needed while cluster CPU PLLs are being set up. Instead of exposing a full programmable mux/divider, it forces a hardware divider setting and publishes a fixed-rate `sys_apcs_aux` clock early in boot.

## Important APIs/Data Structures
- Register definitions `APCS_AUX_OFFSET`, `APCS_AUX_DIV_MASK`, and `APCS_AUX_DIV_2` describe the divider field written in the parent APCS block.
- `qcom_apcs_msm8996_clk_probe()` reads and updates the parent regmap, waits for hardware settling, registers a fixed-rate clock, and exports it.
- `qcom_apcs_msm8996_clk_init()` uses `postcore_initcall()` rather than ordinary module init to register the platform driver earlier than usual.

## Control Flow
Probe looks up the parent regmap, writes the auxiliary divider field at offset `0x50` to divide by two, and delays for 5 microseconds so the hardware clock stabilizes. It then registers a fixed-rate clock named `sys_apcs_aux` at 300 MHz and publishes it as an OF clock provider. The driver itself is registered by `postcore_initcall()`, not `module_platform_driver()`, to ensure this provider is available before later CPU clock setup stages run.

## Dependencies
- A parent APCS regmap supplied by the parent device.
- Core clock, regmap, bitfield, and delay helpers.
- Kconfig selects `QCOM_KRYO_L2_ACCESSORS` and optionally `INTERCONNECT_CLK`, and requires `ARM64`.

## Integration Points
- Acts as an early bootstrap parent for MSM8996 CPU cluster clock setup.
- The Makefile groups this object with `clk-cpu-8996.o` and `clk-cbf-8996.o`, which shows it is only one part of the MSM8996 CPU clock stack.
- Exports a single OF-visible clock provider rather than a complex controller.

## Risks
- The registered 300 MHz rate is assumed from the forced divider and parent topology; it is not measured dynamically.
- Early-init registration is necessary for boot ordering, but it also makes sequencing bugs harder to diagnose because the driver bypasses normal later probe timing.
- `regmap_read()` returns a value into `val` that is never used beyond preserving the side-effect of the read.

## Test/Build Signals
- Built by `CONFIG_QCOM_CLK_APCC_MSM8996`, which also builds two companion objects.
- `postcore_initcall()` is the strongest signal that this code is expected to run very early for boot correctness.
- No selftests are present; the real validation is whether cluster setup can safely consume `sys_apcs_aux`.
