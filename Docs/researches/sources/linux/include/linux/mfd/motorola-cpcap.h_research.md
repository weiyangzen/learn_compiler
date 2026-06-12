# Research: sources/linux/include/linux/mfd/motorola-cpcap.h

## Purpose
This header defines Motorola CPCAP PMIC register offsets, revision/vendor helpers, and an IRQ sense helper prototype. It is built for regmap users and covers interrupt, power, RTC, regulator, audio, charger, ADC, USB, GPIO, LED, one-wire, debug, and test register regions.

## Important APIs/Data Structures
Register constants are grouped by address ranges, including `CPCAP_REG_INT*`, `CPCAP_REG_ASSIGN*`, macro interrupt registers, RTC/time registers, switcher and regulator controls, audio codec registers, charger/coulomb counter registers, ADC registers, USB/ULPI/OTG registers, GPIO registers, LED registers, one-wire registers, and test registers. Helpers include `cpcap_get_revision()`, `cpcap_get_vendor()`, revision decode macros, vendor constants, and `cpcap_sense_virq()`.

## Control Flow
Child drivers use regmap with these offsets to access their own CPCAP blocks. The inline helpers read `CPCAP_REG_VERSC1`, decode revision or vendor fields, and report read failures with `dev_err()`. IRQ-aware users can call `cpcap_sense_virq()` to query sensed interrupt state.

## Dependencies
The header includes `<linux/device.h>` and `<linux/regmap.h>`. It relies on regmap read semantics, device logging, and kernel integer types such as `u16`.

## Integration Points
Regulator, RTC, audio, charger, ADC, USB PHY/OTG, GPIO, LED, and one-wire child drivers all integrate through these register constants. The MFD core provides the shared regmap, and child devices use revision/vendor helpers to branch around chip variants.

## Risks
The header intentionally uses real register offsets for regmap support; changing values would directly break hardware access. The revision helper notes undocumented bit naming, so decoded revision/vendor fields may need validation against hardware. Some register names include historical spelling/case quirks such as `CPCAP_REG_Si2CC2`, which users must reference exactly.

## Test/Build Signals
Build signals include successful compilation of CPCAP MFD and child drivers. Runtime signals include successful regmap reads from `CPCAP_REG_VERSC1`, correct decoded vendor/revision, child drivers accessing their register ranges without regmap errors, and IRQ sense results matching hardware events.
