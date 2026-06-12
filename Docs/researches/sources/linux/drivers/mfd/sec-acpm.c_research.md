# Research: sources/linux/drivers/mfd/sec-acpm.c

## Purpose
This file is the ACPM-backed bus frontend for Samsung S2MPG10 and S2MPG11 PMICs. It exposes common, PMIC, RTC, and meter register spaces as regmaps over the Exynos ACPM PMIC protocol, then delegates common MFD setup to `sec_pmic_probe()`.

## Important APIs/Data Structures
`struct sec_pmic_acpm_platform_data` describes device type, ACPM channel, Speedy channel, and regmap configs. `struct sec_pmic_acpm_shared_bus_context` and `struct sec_pmic_acpm_bus_context` carry ACPM state into the custom regmap bus. `sec_pmic_acpm_regmap_bus` implements `.write`, `.read`, and `.reg_update_bits` through ACPM PMIC ops.

## Control Flow
Probe gets variant data, obtains an ACPM handle from the parent OF node, gets the platform IRQ, allocates shared bus context, creates and attaches the common regmap, creates the PMIC regmap, optionally creates RTC regmap, creates meter regmap, calls `sec_pmic_probe()` with the PMIC regmap and IRQ, and enables wakeup if requested. Shutdown delegates to `sec_pmic_shutdown()`.

## Dependencies
The driver depends on platform devices, Samsung Exynos ACPM firmware protocol, regmap custom bus support, OF/property APIs, Samsung PMIC headers, and `sec-core.h`. It shares common child selection and PM behavior with `sec-common.c` and IRQ setup with `sec-irq.c`.

## Integration Points
OF compatibles are `samsung,s2mpg10-pmic` and `samsung,s2mpg11-pmic`. Named regmaps `common`, `pmic`, `rtc`, and `meter` are available to children or IRQ code depending on variant. The PMIC IRQ flow uses the common regmap as a parent IRQ chip and chains into the PMIC regmap.

## Risks
Bulk ACPM transfers are limited to 8 bytes; regmap users must stay within `max_raw_read` and `max_raw_write`. `regmap_attach_dev()` is used for several named maps, so name/config mistakes break `dev_get_regmap()` users. S2MPG11 has no RTC config in this file, so RTC child support differs from S2MPG10.

## Test/Build Signals
Build with Samsung ACPM firmware protocol, regmap, and Samsung MFD core. Runtime signals include successful ACPM handle acquisition, regmap initialization for each configured register space, chained S2MPG1x IRQ registration, child device creation, and wakeup-source behavior.
