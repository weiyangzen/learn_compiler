# Research: sources/linux/drivers/edac/qcom_edac.c

## Purpose
- Provides EDAC support for Qualcomm LLCC (Last Level Cache Controller) ECC errors in both DRAM data RAM and tag RAM.
- Configures LLCC ECC interrupt routing when needed, decodes syndrome/count/way registers per bank, and supports either interrupt-driven or polling operation.

## Important APIs/Data Structures
- `edac_reg_data[]`: per-error-type metadata table describing syndrome register count plus count/way masks and shifts.
- `struct qcom_llcc_syn_regs`: bundles the three register offsets needed to decode one error class.
- `qcom_llcc_core_setup()`: programs LLCC interrupt-enable and threshold registers if the base LLCC driver has not already configured ECC IRQ routing.
- `qcom_llcc_clear_error_status()`: clears interrupt and counter state for DRAM or TRAM errors.
- `dump_syn_reg_values()` / `dump_syn_reg()`: read syndrome registers, print counts/ways, clear hardware status, and emit EDAC CE/UE events.
- `llcc_ecc_irq_handler()`: iterates over all LLCC banks and checks DRP/TRP interrupt status.

## Control Flow
- Probe receives a prebuilt `struct llcc_drv_data` through `pdev->dev.platform_data`.
- If LLCC ECC IRQ routing has not been configured yet, `qcom_llcc_core_setup()` enables TRP/DRP interrupts and sets the single-bit error threshold.
- Probe allocates an `edac_device_ctl_info` sized as one instance with `num_banks` blocks, sets `panic_on_ue`, and chooses interrupt or polling mode:
  - If `ecc_irq > 0` and `devm_request_irq()` succeeds, it uses interrupt mode and sets `edac_op_state = EDAC_OPSTATE_INT`.
  - Otherwise it assigns `poll_msec = 5000`, sets `edac_check = llcc_ecc_check`, and falls back to polling.
- `llcc_ecc_irq_handler()` loops through banks, reads DRP and TRP status registers, logs whether the error is single-bit or double-bit, and calls `dump_syn_reg()` for each active condition.
- `dump_syn_reg_values()` reads a variable number of syndrome registers, then the error count and ways status, prints them, and clears both interrupt and counter state.
- `dump_syn_reg()` maps the decoded error class to the appropriate `edac_device_handle_ce()` or `edac_device_handle_ue()` call.
- Remove unregisters and frees the EDAC device.

## Dependencies
- Depends on Qualcomm LLCC platform data and regmaps from `<linux/soc/qcom/llcc-qcom.h>`.
- Uses both `edac_mc.h` and `edac_device.h`, though the runtime object is an EDAC device rather than an EDAC memory controller.
- Regmap is the sole hardware access method.

## Integration Points
- Binds as platform driver `"qcom_llcc_edac"`.
- Assumes the core LLCC driver has instantiated and attached `struct llcc_drv_data` to `pdev->dev.platform_data`.
- Integrates with EDAC device reporting per LLCC bank and optionally requests the LLCC-provided ECC IRQ.

## Risks
- The driver depends on external platform data setup; missing or stale `llcc_drv_data` fields would make probe unusable.
- Interrupt and polling paths share the same decode routine, which is good for consistency, but any regmap read failure can cause partial handling on a subset of banks.
- Logging is `KERN_CRIT`-heavy and dumps raw syndrome registers, which is useful for diagnostics but potentially noisy under repeated CE storms.

## Test/Build Signals
- Probe behavior clearly signals whether the driver is operating in interrupt or polling mode.
- Successful syndrome dumping requires the LLCC register-offset tables in platform data to be populated correctly.
- No local injection hook exists; validation depends on real LLCC ECC events or external fault-injection support.
