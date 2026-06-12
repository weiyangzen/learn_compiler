# Research: sources/linux/drivers/regulator/bd718x7-regulator.c

## Purpose
This file implements regulator support for ROHM BD71837 and BD71847 PMICs. It registers buck and LDO rails, supports software-controlled and hardware-state-machine-controlled enable modes, configures DVS levels, handles voltage-monitoring protection masks, and supports DT-described feedback-loop voltage scaling for buck rails.

## Important APIs and Data Structures
- `struct bd718xx_regulator_data` stores the `regulator_desc`, DVS configuration, a primary control-mode init write, and optional additional init writes.
- Descriptor tables `bd71837_regulators[]` and `bd71847_regulators[]` describe the supported rails and chip-specific voltage ranges.
- Ops arrays `bd71837_swcontrol_ops`, `bd71837_hwcontrol_ops`, `bd71847_swcontrol_ops`, and `bd71847_hwcontrol_ops` allow probe to choose operations per regulator depending on DT enable-control policy.
- The `BD718XX_OPS()` macro creates paired software-control and hardware-control regulator ops. Hardware-control ops omit enable/disable and report state through helper callbacks.
- Protection helpers expose under-voltage and over-voltage protection toggles through regulator core APIs by masking or unmasking PMIC monitor bits.

## Control Flow
Voltage changes for LDOs can temporarily disable voltage monitoring. `voltage_change_prepare()` checks whether the rail is enabled, compares current and target voltages, and masks the relevant LDO voltage monitor if the voltage is increasing. `voltage_change_done()` waits briefly and restores the monitor mask if it was changed.

BD71837 has stricter voltage-changing paths for some pickable-range regulators: `bd71837_set_voltage_sel_pickable_restricted()` rejects changes while enabled. Other restricted paths use monitor masking around the generic regmap setter.

`get_special_regulators()` walks the parent `regulators` DT node. A child with `rohm,no-regulator-enable-control` is marked for hardware state-machine enable control. A child with `rohm,fb-pull-up-microvolt` triggers `setup_feedback_loop()`, which adjusts the descriptor's linear voltage ranges according to feedback pull-up resistor properties.

`bd718xx_probe()` gets the parent regmap, chooses the BD71837 or BD71847 descriptor table and ops arrays, unlocks PMIC register locks, optionally changes reset transitions from SNVS to READY, parses special regulator DT properties, then registers each regulator. After registration, it may write the descriptor's control-mode init bits to take software control, unless DT or SNVS/always-on/boot-on constraints require leaving enable control to hardware. Additional init writes handle known quirks such as masking BD71837 LDO5/LDO6 voltage monitoring during shutdown sequencing.

## Dependencies
- Parent regmap and chip type supplied by the ROHM MFD platform device.
- Register and ID constants from `linux/mfd/rohm-bd718x7.h`.
- ROHM DVS helper `rohm_regulator_set_dvs_levels()` and restricted voltage setter helpers.
- Regulator core APIs for linear ranges, pickable ranges, ramp delay, protection callbacks, and OF matching.
- Device tree properties under `regulators`: `rohm,no-regulator-enable-control`, `rohm,fb-pull-up-microvolt`, `rohm,feedback-pull-up-r1-ohms`, and `rohm,feedback-pull-up-r2-ohms`; parent property `rohm,reset-snvs-powered`.

## Integration Points
- Platform IDs are `bd71837-pmic` and `bd71847-pmic`; driver name and alias are `bd718xx-pmic`.
- Each regulator descriptor uses `of_match` names from the chip-specific table and expects children under `regulators`.
- DVS-level parsing is integrated through descriptor `of_parse_cb` for DVS bucks.
- The regulator framework calls protection callbacks for UVP/OVP enablement, while regmap mask writes implement the hardware control.

## Risks
- Some descriptor data is mutated in place based on DT feedback-loop properties. The source comment notes this can be problematic if multiple PMICs of this family are controlled by one processor.
- Hardware-controlled enable mode uses synthetic `is_enabled` behavior for many rails (`always_enabled_by_hwstate` or `never_enabled_by_hwstate`), so consumers may see assumed RUN-state status rather than an atomic hardware-state read.
- Reset transition changes can affect boot and poweroff behavior. The SNVS handling logic depends on constraints such as `always_on` and `boot_on`.
- Voltage-monitor masking around LDO voltage increases relies on a fixed 1 ms wait and correct restoration. Error paths log restoration failures but cannot undo all consequences.

## Test and Build Signals
- Build should cover both BD71837 and BD71847 configurations with regulator and MFD support.
- DT tests should cover software-control rails, `rohm,no-regulator-enable-control`, reset SNVS policy, and feedback-loop scaling.
- Runtime tests should verify voltage changes while enabled, rejection for restricted BD71837 pickable regulators, UVP/OVP toggling, and DVS/ramp behavior on DVS bucks.
- Probe logs should show successful lock release, optional reset-target update, and regulator registration for each chip table.
