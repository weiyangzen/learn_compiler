# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-apq8064.c

## Purpose
This file describes the Qualcomm APQ8064 TLMM pin controller to the shared MSM pinctrl core. It enumerates APQ8064 pins, pin groups, mux functions, register offsets, GPIO interrupt bit positions, and device-tree binding for the `qcom,apq8064-pinctrl` platform driver.

## Important APIs/Data Structures
- `apq8064_pins` lists GPIO pins 0-89 plus SDC1 and SDC3 special pins 90-95.
- `DECLARE_APQ_GPIO_PINS`, `PINGROUP`, and `SDC_PINGROUP` generate `struct msm_pingroup` entries for normal GPIO groups and fixed SD-card control groups.
- `enum apq8064_functions`, the `*_groups` string arrays, and `apq8064_functions[]` define mux names and the pin groups each function can select.
- `apq8064_groups` holds 90 GPIO groups plus 6 SDC groups.
- `apq8064_pinctrl` is the `struct msm_pinctrl_soc_data` passed to `msm_pinctrl_probe()`, with `.ngpios = 90`.

## Control Flow
- `arch_initcall(apq8064_pinctrl_init)` registers `apq8064_pinctrl_driver` early in boot.
- Device-tree matching on `qcom,apq8064-pinctrl` invokes `apq8064_pinctrl_probe()`.
- Probe delegates all runtime registration to the shared core with `msm_pinctrl_probe(pdev, &apq8064_pinctrl)`.
- `module_exit(apq8064_pinctrl_exit)` unregisters the platform driver when built as removable module code.

## Dependencies
- Includes Linux module, OF, and platform-device headers.
- Depends on `pinctrl-msm.h` for `struct msm_pingroup`, `struct msm_pinctrl_soc_data`, `msm_pinctrl_probe()`, and Qualcomm pinctrl conventions.
- Depends on the generic pinctrl macro `PINCTRL_PIN()` and the MSM core's interpretation of register fields such as `.mux_bit`, `.pull_bit`, `.drv_bit`, and interrupt bits.

## Integration Points
- Device trees integrate through `compatible = "qcom,apq8064-pinctrl"`.
- The Makefile builds this object under `CONFIG_PINCTRL_APQ8064`.
- Downstream consumers select mux functions such as GSBI, HDMI, MI2S, Riva, Slimbus, TSIF, USB HSIC, SDC2/SDC4, and GPIO by referencing the function and group names defined here.
- GPIO and interrupt behavior is implemented by the shared MSM pinctrl core using the register offsets embedded in each pingroup.

## Risks
- Register arithmetic is table-driven: a wrong `PINGROUP()` id or bit position misprograms mux, drive, pull, output-enable, or interrupt control for that pin.
- The SDC groups are non-GPIO special cases with no interrupt or input/output bits; treating them like normal GPIOs would be invalid.
- `APQ_MUX_NA` placeholders occupy mux slots, so function enum ordering and per-group mux slot ordering must remain synchronized.
- `.ngpios = 90` intentionally excludes SDC pins; increasing it accidentally would expose non-GPIO pins through GPIO paths.

## Test/Build Signals
- Build signal: `CONFIG_PINCTRL_APQ8064` should compile this file with the shared `pinctrl-msm.o`.
- Probe signal: a device-tree node with `qcom,apq8064-pinctrl` should register pinctrl, pinmux, GPIO, and IRQ support through the MSM core.
- Functional signal: selecting representative functions such as GSBI, HDMI, MI2S, SDC, and GPIO should program the expected group registers.
- Failure signal: pinctrl lookup errors, GPIO IRQ failures, or bad peripheral routing on APQ8064 boards point to mismatched groups, functions, or register offsets in this table.
