# Research: sources/linux/drivers/usb/typec/tcpm/qcom/qcom_pmic_typec_port.c

## Purpose
This file implements the Qualcomm PMIC Type-C port sub-block for the Qualcomm PMIC TCPM driver. It handles CC status/control, VBUS regulator control, VCONN control, attach/VBUS IRQ forwarding, and Type-C toggling mode setup.

## Important APIs/Data Structures
- `struct pmic_typec_port` stores device/regmap/base, IRQ data, VBUS regulator and lock, CC debounce state, delayed debounce work, and a spinlock for register operations.
- `qcom_pmic_typec_port_get_vbus()` and `qcom_pmic_typec_port_set_vbus()` implement TCPM VBUS callbacks.
- `qcom_pmic_typec_port_get_cc()`, `qcom_pmic_typec_port_set_cc()`, and `qcom_pmic_typec_port_start_toggling()` implement CC detection and role/toggling callbacks.
- `qcom_pmic_typec_port_set_vconn()` controls VCONN on the inactive CC pin.
- `pmic_typec_port_isr()` translates PMIC IRQs into `tcpm_vbus_change()` and `tcpm_cc_change()` notifications.
- `qcom_pmic_typec_port_probe()` installs all port callbacks and start/stop hooks into the aggregate driver.

## Control Flow
Probe allocates state, validates resource IRQ count, gets the `vdd-vbus` regulator, initializes locks and debounce work, requests each named IRQ with `IRQF_NO_AUTOEN`, and installs TCPM callbacks. Start enables PMIC interrupt sources, starts in try-sink mode, configures software VCONN control and attach-source exit behavior, stores the TCPM port, then enables IRQs. IRQ handling reads misc status under spinlock, determines whether VBUS or CC changed, and notifies TCPM after unlocking. Stop disables all requested IRQs.

## Dependencies
The file depends on platform IRQs, regmap, regulator framework, delayed work, TCPM, Type-C constants, and the shared Qualcomm PMIC Type-C headers.

## Integration Points
It is the Type-C electrical control half of `qcom_pmic_typec.c`, supplying core TCPC callbacks before the top-level driver calls `tcpm_register_port()`. It relies on resource data from `pm8150b_port_res` and named interrupts in firmware.

## Risks
The file as present includes apparent defects: `misc_to_cc(msic)` and `misc_to_vconn(msic)` macros use `misc` rather than the parameter name, and `pmic_typec_port_isr()` contains a duplicated `cc_change = true;`. The `misc` and `attached` variables in `qcom_pmic_typec_port_get_cc()` can be logged after an early read failure before being initialized. CC debounce returns `-EBUSY` to TCPM while delayed work is active, so timing affects state-machine progress. VBUS toggling returns success even after polling warns about missing vSafe transition.

## Test/Build Signals
Build should catch the macro parameter typo depending on warning/error paths and should compile all callback assignments. Runtime tests should validate named IRQ setup, CC readings for sink/source/audio states, debounced attach/detach, VBUS regulator transitions and vSafe polling, VCONN orientation, and start/stop IRQ behavior.
