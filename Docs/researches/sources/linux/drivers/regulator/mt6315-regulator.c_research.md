# Research: sources/linux/drivers/regulator/mt6315-regulator.c

## Purpose
This file implements an SPMI regulator driver for the MediaTek MT6315 PMIC. It exposes buck regulators with linear voltage ranges, mode control, status reporting, and a shutdown-time power-off sequence.

## Important APIs/Data Structures
`struct mt6315_regulator_info` wraps a regulator descriptor with status and mode metadata. `struct mt_regulator_init_data` stores per-buck mode-set masks selected by SPMI USID. `struct mt6315_chip` stores device and regmap pointers for shutdown. `MT_BUCK` builds buck descriptors in `mt6315_regulators[]`. `mt6315_volt_range_ops` contains generic regmap voltage/enable operations plus MT6315 mode and status callbacks.

## Control Flow
`mt6315_regulator_probe()` initializes an extended SPMI regmap, allocates private chip and mode-mask data, selects coupled mode masks based on `pdev->usid`, registers all buck descriptors, and stores chip data for shutdown. Mode callbacks map regulator framework modes to MT6315 hardware mode fields and update per-USID mode registers. Status reads debug/status bits and reports on/off. `mt6315_regulator_shutdown()` writes protected key registers, enables the power-off sequence bit, then locks protection again.

## Dependencies
The driver depends on SPMI, regmap, regulator core, OF matching, MediaTek MT6315 regulator ID/register definitions, and module infrastructure.

## Integration Points
OF matching is through the MT6315 compatible table in this file, and the SPMI USID affects mode coupling behavior. The driver registers as `mt6315-regulator` and uses `module_spmi_driver()`. Shutdown integrates with system power-off sequencing through the SPMI driver's shutdown callback.

## Risks
Mode-setting masks differ by USID, so incorrect SPMI addressing can couple or decouple buck modes incorrectly. Shutdown writes protected registers; failures are only logged after combined return accumulation. The mode mapping accepts only known regulator modes, and invalid mode requests return errors. Descriptor and register constants must align with the included public MT6315 headers.

## Test/Build Signals
Build tests should include SPMI, regmap, OF, and regulator support. Probe tests should cover different USIDs, regmap initialization failure, all buck registrations, and mode set/get/status operations. Shutdown tests should verify key unlock, ELR bit update, key relock, and error logging.
