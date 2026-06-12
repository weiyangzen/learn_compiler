# Research: sources/linux/drivers/usb/typec/tcpm/qcom/qcom_pmic_typec_pdphy.c

## Purpose
This file implements the Qualcomm PMIC USB PD PHY sub-block used by the Qualcomm PMIC TCPM driver. It handles PD RX/TX register programming, hard reset signaling, IRQ dispatch, PD PHY power, and TCPM PD callbacks.

## Important APIs/Data Structures
- `struct pmic_typec_pdphy` stores device, TCPM port, regmap/base, IRQ table, work items, VDD regulator, and a spinlock for register atomicity.
- `qcom_pmic_typec_pdphy_pd_transmit()` routes TCPM signal or payload transmission to register programming helpers.
- `qcom_pmic_typec_pdphy_pd_receive()` reads a received PD message and calls `tcpm_pd_receive()`.
- `qcom_pmic_typec_pdphy_isr()` maps per-IRQ virtual IDs to TCPM transmit completion, receive handling, or hard-reset work.
- `qcom_pmic_typec_pdphy_probe()` allocates state, gets `vdd-pdphy`, requests named IRQs, installs TCPC PD callbacks, and sets start/stop hooks.

## Control Flow
Probe validates resource IRQ count, allocates IRQ data, gets the regulator, initializes lock/work, requests each named IRQ with `IRQF_NO_AUTOEN`, and installs callbacks into the aggregate `tcpc_dev`. Start enables the regulator, stores the TCPM port, resets/enables the PD PHY, then enables IRQs. Stop disables IRQs, resets the PHY, and disables the regulator. TX paths clear the TX control register, write header/payload/size when needed, and assert send bits. RX IRQ reads size/status/buffer, returns ownership to hardware, then notifies TCPM.

## Dependencies
The file depends on platform IRQ names, regmap, regulator framework, TCPM/PD helpers, workqueues, spinlocks, and the shared Qualcomm PMIC Type-C headers.

## Integration Points
It is called by `qcom_pmic_typec.c` when the matched PMIC has a PD PHY resource table. It fills `set_pd_rx`, `set_roles`, and `pd_transmit` in the shared `tcpc_dev`, and reports PD events to TCPM through standard callbacks.

## Risks
The file contains a duplicated `return ret;` line after regulator enable in `qcom_pmic_typec_pdphy_start()`, which is unreachable but suspicious. `receive_work` is present in the structure but not initialized or used. RX size handling comments and `size += 1` need hardware-specific validation because off-by-one errors would corrupt PD message parsing. Spinlocked regmap access assumes the underlying regmap operations are safe in that context.

## Test/Build Signals
Build should compile the real PD PHY path and catch unreachable-code warnings depending on flags. Runtime tests should verify named IRQ acquisition, regulator enable/disable, hard reset handling through `sig-rx`, payload TX completion/failure/discard IRQs, RX message delivery to TCPM, and correct operation after stop/start cycles.
