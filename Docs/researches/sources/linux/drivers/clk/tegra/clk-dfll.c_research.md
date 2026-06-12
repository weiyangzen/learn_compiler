# Research: sources/linux/drivers/clk/tegra/clk-dfll.c

## Purpose
Implements Tegra’s DFLL (Digital Frequency Locked Loop) clock and voltage-control driver. It couples a clock provider with runtime PM, reset handling, PMIC interfacing over I2C or PWM, OPP-based voltage/frequency tables, debugfs, and SoC-specific callbacks.

## Important APIs/data structures
- `enum dfll_ctrl_mode`: software-visible DFLL lifecycle states (`UNINITIALIZED`, `DISABLED`, `OPEN_LOOP`, `CLOSED_LOOP`).
- `struct dfll_rate_req`: cached translation from requested rate to LUT index and DFLL request bits.
- `struct tegra_dfll`: central driver state holding clocks, resets, MMIO bases, LUTs, DT parameters, PMU mode, and exported `clk_hw`.
- Key helpers:
  - `dfll_calculate_rate_request()`
  - `dfll_request_rate()`
  - `dfll_enable()/dfll_disable()`
  - `dfll_lock()/dfll_unlock()`
  - `dfll_build_lut()`
  - `dfll_fetch_common_params()`, `dfll_fetch_i2c_params()`, `dfll_fetch_pwm_params()`
  - `dfll_init()` and `dfll_register_clk()`
- Exported interfaces:
  - `tegra_dfll_register()`
  - `tegra_dfll_unregister()`
  - `tegra_dfll_runtime_suspend()/resume()`
  - `tegra_dfll_suspend()/resume()`

## Control flow
Registration starts in `tegra_dfll_register()`: validate SoC data, acquire resets, parse DT parameters, choose PMU interface mode, build a voltage LUT from OPP/regulator data, map four MMIO regions, get supporting clocks, initialize the hardware, register the DFLL output clock, and optionally create debugfs entries. Hardware initialization deasserts resets, prepares the reference/soc/i2c clocks, enables runtime PM, programs default tuning and monitor parameters, configures open-loop mode, and initializes the output interface. CCF operations then expose the DFLL as a clock whose `enable()` path transitions from disabled to open-loop to closed-loop, whose `set_rate()` caches or immediately programs a frequency request, and whose `disable()` path unlocks back to open loop before powering down. Suspend/resume logic requires the DFLL to be disabled across system suspend, then reinitializes register state on resume.

## Dependencies
- CCF, runtime PM, reset controller, regulator, OPP, pinctrl, OF, debugfs, and SoC-specific CVB data.
- `clk-dfll.h` for external contracts and `cvb.h` for voltage/frequency characterization tables.
- External SoC callbacks for clock trimmers and voltage alignment behavior.

## Integration points
- Used by SoC-specific Tegra DFLL shim drivers via the exported register/unregister and PM callbacks.
- Publishes a clock provider named by `clock-output-names`.
- Consumes OPP data from `soc->dev` and PMIC/regulator information to construct the hardware lookup table.
- Supports both I2C-driven PMIC voltage programming and PWM-driven regulators.

## Risks
- The state machine is complex: incorrect sequencing between disabled/open-loop/closed-loop can leave clocks or voltages inconsistent.
- Runtime PM enable/disable paths assume the ref/soc/i2c clocks have already been prepared and that system code respects the DFLL disable-before-suspend/remove contract.
- LUT construction depends on DT, regulator voltage tables, and OPP completeness; missing or misaligned voltage entries produce hard probe failures.

## Test/build signals
- Built when `CONFIG_TEGRA_CLK_DFLL` is enabled and therefore `PM_OPP` is selected.
- Strong runtime signals are successful probe, clock registration, valid LUT construction, and correct enable/rate/lock behavior under cpufreq or DFLL consumers.
- Debugfs support provides register and state observability, but there are no selftests in the file.
