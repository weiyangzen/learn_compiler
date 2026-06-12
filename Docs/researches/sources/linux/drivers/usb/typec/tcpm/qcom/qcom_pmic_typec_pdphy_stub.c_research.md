# Research: sources/linux/drivers/usb/typec/tcpm/qcom/qcom_pmic_typec_pdphy_stub.c

## Purpose
This file provides a no-hardware PD PHY implementation for Qualcomm PMIC Type-C variants that have the Type-C port block but no PD PHY block.

## Important APIs/Data Structures
- `qcom_pmic_typec_pdphy_stub_probe()` installs stub `set_pd_rx`, `set_roles`, `pd_transmit`, `pdphy_start`, and `pdphy_stop` callbacks into `struct pmic_typec`.
- `qcom_pmic_typec_pdphy_stub_pd_transmit()` logs the transmit request and immediately reports `TCPC_TX_SUCCESS`.

## Control Flow
The top-level driver calls this probe when the matched resource table has no PD PHY resources. Start and stop are no-ops. Runtime TCPM PD callbacks return success without touching hardware; transmit completion is reported synchronously.

## Dependencies
It depends on TCPM/PD types, string choice helpers for logging `set_pd_rx`, and the shared Qualcomm PMIC Type-C headers.

## Integration Points
This stub allows `qcom_pmic_typec.c` to register a TCPM port for PMICs such as PMI632 without a real PD PHY while still satisfying TCPM callback requirements.

## Risks
Because transmit always completes successfully and receive is a no-op, this implementation must only be used where PD messaging is intentionally unsupported or handled elsewhere. If accidentally selected for PD-capable hardware, TCPM would observe false successful transmissions and no incoming messages.

## Test/Build Signals
Build should link the stub into `qcom_pmic_tcpm`. Runtime validation for no-PD variants should confirm probe succeeds, TCPM can call PD callbacks without crashes, and no real PD negotiation is expected.
