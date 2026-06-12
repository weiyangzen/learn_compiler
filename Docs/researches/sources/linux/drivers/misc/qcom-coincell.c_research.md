# Research: sources/linux/drivers/misc/qcom-coincell.c

## Purpose
Configures Qualcomm PMIC coincell charger registers from device-tree properties.

## Important APIs/Data Structures
`struct qcom_coincell` holds device, regmap, and base address. Register offsets are `RSET`, `VSET`, and `ENABLE`; supported resistor and voltage values are encoded in `qcom_rset_map` and `qcom_vset_map`.

## Control Flow
Probe obtains the parent regmap, reads the `reg` base address, checks whether `qcom,charger-disable` is present, and if enabled reads `qcom,rset-ohms` and `qcom,vset-millivolts`. Configuration validates those values against maps, writes RSET and VSET indices, and writes enable. Disable writes zero to the enable register.

## Dependencies
Depends on platform devices, OF properties, parent regmap, and module platform-driver registration.

## Integration Points
Matches `qcom,pm8941-coincell` child nodes under a Qualcomm PMIC regmap provider. Device-tree properties are the only runtime policy input.

## Risks
Unsupported property values fail probe. The note about PM8921 voltage encoding indicates this map is not universal across all PMICs.

## Test/Build Signals
Runtime tests should verify enabled and disabled DT configurations, invalid resistor/voltage rejection, regmap write failures, and correct register offsets from `reg`.
