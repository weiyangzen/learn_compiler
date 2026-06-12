# Research: sources/linux/drivers/pwm/pwm-fsl-ftm.c

## Purpose
Freescale/NXP FlexTimer Module PWM driver for VF610, i.MX8QM, and S32G2-style FTM blocks. It exposes a multi-channel PWM chip over platform/OF while handling the FTM constraint that all channels share one counter period.

## Important APIs/Data Structures
- `struct fsl_pwm_chip` stores the regmap, per-chip period configuration, IPG/interface clock, selectable FTM clocks, and SoC capability data.
- `struct fsl_pwm_periodcfg` records clock source, prescaler, and MOD period used by currently running channels.
- `struct fsl_ftm_soc` selects channel count and register capability quirks (`has_enable_bits`, `has_flt_reg`).
- PWM ops are `.request`, `.free`, and `.apply`; register access goes through `devm_regmap_init_mmio_clk()` and FTM register definitions from `<linux/fsl/ftm.h>`.

## Control Flow
Probe allocates a PWM chip with SoC-specific channel count, maps registers, initializes a regmap clocked by `ftm_sys`, acquires `ftm_sys`, `ftm_fix`, `ftm_ext`, `ftm_cnt_clk_en`, and optional `ipg`, registers the chip, then initializes CNTIN/OUTINIT/OUTMASK. Request enables the IPG clock and optional channel enable bit. Apply disables by masking output and dropping counter/source clocks, or calculates a period clock/prescaler/MOD, enforces shared-period rules, writes SC/MOD/CnSC/CV/POL under FTM write-protection control, then enables clocks and clears the output mask. Suspend switches regmap to cache-only and disables clocks for requested/enabled PWMs; resume restores clocks and syncs the regcache.

## Dependencies
Depends on platform resources, OF match data, common clock framework, regmap MMIO, PM sleep hooks, and FTM register definitions. SoC bindings must provide named clocks and compatible strings.

## Integration Points
Registers as `fsl-ftm-pwm` with OF compatibles `fsl,vf610-ftm-pwm`, `fsl,imx8qm-ftm-pwm`, and `nxp,s32g2-ftm-pwm`. PWM consumers integrate through the PWM core; suspend/resume relies on platform PM.

## Risks
All channels share one period, so changing period while another PWM is enabled returns `-EBUSY`. Clock source switching must keep old/new clocks balanced. OUTMASK probing assumes low 8 bits even on six-channel S32G2. Resume ignores clock/regcache sync errors. Duty calculation depends on the cached `fpc->period`, so failed period writes would corrupt later conversions.

## Test/Build Signals
Build coverage comes from enabling this driver and its platform clock/regmap dependencies in a Linux kernel build. Runtime validation should cover probe with all required clocks, shared-period `-EBUSY`, polarity changes, disable/enable clock balancing, and suspend/resume register restoration.
