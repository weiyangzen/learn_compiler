# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-sm6375.c

## Purpose

This file is the Qualcomm SM6375 TLMM pin controller description. It does not implement generic pinctrl algorithms itself; it supplies SM6375-specific pin descriptors, mux functions, pin groups, special SDC/UFS groups, wake IRQ mappings, and platform-driver glue to the shared `pinctrl-msm` core.

## Important APIs/data structures

- `sm6375_pins` enumerates GPIO pins plus non-GPIO special pins used by the TLMM block. GPIO pins are named `GPIO_<n>`, while SDC and UFS pins are represented by dedicated pin arrays such as `sdc1_clk_pins`, `sdc2_data_pins`, and `ufs_reset_pins`.
- `enum sm6375_functions` defines all mux IDs used by this SoC. Function names become `msm_mux_<name>` values consumed by pin group definitions.
- `sm6375_functions` is the exported `struct pinfunction` table mapping each mux function to the string groups that can select it.
- `sm6375_groups` is the main `struct msm_pingroup` table. GPIO groups use `PINGROUP`, SDC groups use `SDC_PINGROUP`, and UFS reset uses `UFS_RESET`.
- `sm6375_mpm_map` maps selected GPIOs to MPM wake interrupt numbers.
- `sm6375_tlmm` is the `struct msm_pinctrl_soc_data` instance passed into the common driver. It provides pins, functions, groups, `ngpios = 157`, and the wake IRQ map.

## Control flow

At init time, `arch_initcall(sm6375_tlmm_init)` registers `sm6375_tlmm_driver`. Device-tree matching on `qcom,sm6375-tlmm` causes `sm6375_tlmm_probe()` to run. The probe function immediately delegates to `msm_pinctrl_probe(pdev, &sm6375_tlmm)`, so all runtime pinctrl, GPIO, and interrupt behavior is handled by the shared MSM pinctrl core using this file's static tables.

The `PINGROUP` macro encodes each GPIO group's register offsets as `REG_SIZE * id` plus fixed offsets for I/O and interrupt registers. It also declares common bit positions for mux, pull, drive strength, output enable, input/output value, interrupt enable/status, target, polarity, and detection fields. SM6375 GPIO groups include eGPIO metadata bits `egpio_enable = 12` and `egpio_present = 11`, but the SoC data does not advertise a top-level `egpio_func`.

## Dependencies

- Linux platform-driver, module, and OF matching APIs from `<linux/platform_device.h>`, `<linux/module.h>`, and `<linux/of.h>`.
- Shared Qualcomm MSM pinctrl definitions and probe path from `"pinctrl-msm.h"`.
- Device-tree nodes using the compatible string `qcom,sm6375-tlmm`.
- The common pinctrl core interprets `struct msm_pinctrl_soc_data`, `struct msm_pingroup`, `PINCTRL_PINGROUP`, `MSM_PIN_FUNCTION`, and wake IRQ mapping data.

## Integration points

- Board DTS pinctrl states reference the function and group names declared here, for example QUP, CCI, MDP vsync, QDSS, UIM, USB PHY, LPASS, SDC, and UFS reset groups.
- GPIO consumers interact through the GPIO/pinctrl provider registered by `msm_pinctrl_probe`.
- Interrupt consumers rely on the per-group interrupt register fields and `sm6375_mpm_map` for wake-capable GPIO routing.
- Storage controller nodes depend on the special SDC and UFS reset groups, which use nonstandard register layouts and disable unsupported mux/IRQ fields with `-1`.

## Risks

- The tables are dense and hardware-specific; an incorrect group function, pin number, or register offset can silently route a board signal to the wrong pad.
- `ngpios = 157` must stay aligned with the GPIO range and the special pins after it. GPIO/SDC/UFS numbering mistakes can break GPIO chip sizing or pinctrl state lookup.
- Wake IRQ map entries must match the platform interrupt controller/MPM wiring. A wrong mapping can prevent suspend wake or wake the system from the wrong GPIO.
- `PINGROUP` always advertises ten function slots, so placeholder `_` entries and enum ordering must remain consistent with `msm_mux_*` constants.

## Test/build signals

- A kernel build covering this file should catch missing enum/function symbols, malformed initializers, and driver registration errors.
- Device-tree binding or boot tests on SM6375 hardware should verify the `qcom,sm6375-tlmm` match, GPIO registration, pin state application, and storage pin states.
- Suspend/resume testing should include wake-capable GPIOs from `sm6375_mpm_map`.
- Runtime smoke signals include successful pinctrl state selection for QUP/CCI/UIM/USB/QDSS users and absence of TLMM probe errors.
