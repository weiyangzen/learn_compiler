# Research: sources/linux/drivers/soc/qcom/spm.c

## Purpose
Programs Qualcomm SAW/SPM power-controller registers for CPU or L2 low-power sequences and, on supported SPM v1.1 CPU instances, exposes a regulator interface for CPU voltage selection.

## Important APIs/Data Structures
- `enum spm_reg` indexes abstract SPM registers.
- `struct spm_reg_data` supplies SoC-specific register offsets, control values, PMIC data, sleep sequences, start indices, optional voltage callback, regulator range, ramp delay, and initial voltage.
- `struct spm_driver_data` carries mapped registers, selected SoC data, current voltage selector, and CPU binding.
- `spm_set_low_power_mode()` is exported by include dependency expectations and writes the SPM control start index.
- Regulator operations are `spm_set_voltage_sel()`, `spm_get_voltage_sel()`, `regulator_list_voltage_linear_range`, and `regulator_set_voltage_time_sel`.

## Control Flow
`spm_dev_probe()` maps MMIO, selects match data from the OF table, writes the bytecode sequence area before control registers, programs AVS/config/delay/PMIC registers, sets standby as the default low-power mode, and optionally registers the regulator when regulator support is enabled. Sequence-first programming prevents a reset-held CPU from triggering an incomplete state-machine sequence.

Voltage changes for v1.1 call `spm_set_voltage_sel()`, which stores the selector and invokes the SoC-specific `set_vdd` callback on the CPU owning the SAW node. `smp_set_vdd_v1_1()` disables AVS if active, resets the state machine, updates VCTL/PMIC data fields, polls status for the target vlevel, updates AVS min/max, and restores AVS.

## Dependencies
Uses platform MMIO resources, OF match data, SMP cross-calls, regulator framework, `linear_range`, bitfield helpers, `read_poll_timeout_atomic`, and the Qualcomm `soc/qcom/spm.h` sleep-mode definitions.

## Integration Points
- Compatible strings cover MSM/APQ/SDM SAW2 variants from v1.1 through v4.1.
- CPU-bound regulator support relies on CPU nodes having `qcom,saw` phandles back to this device.
- Low-power users call into SPM sleep-mode programming through the qcom SPM interface.
- The optional child/regulator node is matched as `regulator`.

## Risks
Register-offset tables omit unsupported registers; helpers silently skip zero offsets, so bad SoC data can produce partial programming. Voltage programming must run on the owning CPU and can time out if status never reaches the requested vlevel. Initial voltage calculation and linear range data must match hardware or registration may undervolt or reject valid selectors.

## Test/Build Signals
Probe success requires a valid MMIO resource and compatible match. Runtime signs include successful sequence/control programming, standby mode set without timeout, regulator registration for APQ8064-style CPU SPM, and no rate-limited voltage timeout errors during OPP changes.
