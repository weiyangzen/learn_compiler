# Research: sources/linux/drivers/reset/reset-qcom-pdc.c

## Purpose
Provides a Qualcomm PDC global reset controller for SDM845 and SC7280-style power-domain controller blocks. It exposes named PDC synchronization resets from DT bindings through the Linux reset-controller framework.

## Important APIs/Data Structures
`struct qcom_pdc_reset_map` maps each reset ID to a bit. `struct qcom_pdc_reset_desc` carries the per-SoC reset table, number of resets, and register offset. `struct qcom_pdc_reset_data` stores `reset_controller_dev`, regmap, and descriptor. The exported reset operations are assert and deassert only.

## Control Flow
Probe reads match data, ioremaps the MMIO resource, initializes a 32-bit regmap, fills `rcdev`, and registers it with `devm_reset_controller_register()`. Assert/deassert compute `BIT(desc->resets[idx].bit)` and update the SoC-specific PDC sync reset register.

## Dependencies
Depends on platform devices, OF matching, `regmap-mmio`, reset-controller core, and Qualcomm reset DT binding IDs from `qcom,sdm845-pdc.h`.

## Integration Points
Compatible strings `qcom,sc7280-pdc-global` and `qcom,sdm845-pdc-global` select descriptor tables. Reset consumers reference IDs from the Qualcomm PDC binding.

## Risks
The ops assume the reset core passes valid IDs; out-of-range indices would read past the descriptor table. Incorrect compatible data or offset would toggle unrelated PDC bits.

## Test/Build Signals
Build coverage comes from compiling the platform driver and binding headers. Runtime signals are successful regmap initialization and reset consumers observing expected PDC assert/deassert behavior.
