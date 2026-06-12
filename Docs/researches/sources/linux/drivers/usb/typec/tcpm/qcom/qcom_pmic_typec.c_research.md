# Research: sources/linux/drivers/usb/typec/tcpm/qcom/qcom_pmic_typec.c

## Purpose
This file is the top-level Qualcomm PMIC Type-C TCPM platform driver. It aggregates a PMIC Type-C port block and either a PD PHY block or a PD PHY stub into one `tcpc_dev` registered with TCPM.

## Important APIs/Data Structures
- `struct pmic_typec_resources` pairs per-compatible port and PD PHY resource tables.
- `struct pmic_typec` from `qcom_pmic_typec.h` holds the shared TCPM device, sub-block handles, and start/stop hooks.
- `qcom_pmic_typec_probe()` gets the parent regmap, reads base addresses from `reg`, probes sub-blocks, obtains the connector fwnode, registers TCPM, starts the port and PD PHY, and adds a DP HPD bridge.
- `qcom_pmic_typec_remove()` stops sub-blocks and unregisters TCPM.

## Control Flow
Probe matches a resource table by OF compatible, allocates `struct pmic_typec`, initializes a trivial `tcpc.init`, gets the parent PMIC regmap, reads the first base for the Type-C port, then conditionally reads the second base and probes the PD PHY or uses the stub. After sub-block callback tables are installed, it registers a TCPM port using the connector child fwnode and starts the hardware blocks in port-then-PD order. Error unwinding stops started blocks and releases the fwnode.

## Dependencies
The driver depends on platform devices, OF matching/properties, parent regmap, TCPM, USB role/typec mux headers, regulators through sub-blocks, and DRM DP HPD bridge support.

## Integration Points
It binds compatibles `qcom,pm8150b-typec` and `qcom,pmi632-typec`. PM8150B uses both port and PD PHY resources; PMI632 uses the port resource plus PD PHY stub. It is the owner that combines callbacks from `qcom_pmic_typec_port.c` and `qcom_pmic_typec_pdphy.c` into a single TCPM-facing `tcpc_dev`.

## Risks
Probe assumes the `reg` property has the required number of base addresses for the matched resource set. If `tcpm_register_port()` succeeds but a later start step fails, the error path must preserve correct stop ordering. The stub path reports PD transmit success without real PD hardware, suitable only for variants intended to operate without PD PHY.

## Test/Build Signals
Build should link all Qualcomm subcomponents into `qcom_pmic_tcpm`. Runtime tests should probe both PM8150B and PMI632-style resource sets, verify TCPM registration, confirm connector fwnode release on failures, and exercise DP HPD bridge allocation.
