# Research: sources/linux/drivers/usb/typec/tcpm/qcom/qcom_pmic_typec.h

## Purpose
This header defines the shared Qualcomm PMIC Type-C aggregate state used by the top-level driver, Type-C port block, and PD PHY block.

## Important APIs/Data Structures
- `struct pmic_typec` stores the device, registered TCPM port, `struct tcpc_dev` callbacks, pointers to port and PD PHY private objects, and start/stop function pointers for both sub-blocks.
- `tcpc_to_tcpm()` converts from embedded `struct tcpc_dev` to the aggregate `struct pmic_typec`.

## Control Flow
There is no executable control flow. Sub-block probe functions fill callback pointers and private pointers in `struct pmic_typec`; the top-level probe invokes the start hooks after TCPM registration.

## Dependencies
The header assumes declarations for `struct device`, `struct tcpm_port`, and `struct tcpc_dev` are available through includers.

## Integration Points
It is included by all Qualcomm PMIC Type-C submodules so they can attach TCPC callbacks and retrieve aggregate state from TCPM callback invocations.

## Risks
The aggregate uses function pointers that must be populated by either the real PD PHY probe or the stub probe before the top-level driver starts hardware. Missing callback assignment would fail at runtime. Structure changes affect all sub-blocks.

## Test/Build Signals
Compilation of all Qualcomm PMIC Type-C objects validates the shared declarations. Runtime probe should verify every start/stop pointer is assigned before use.
