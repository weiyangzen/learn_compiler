# Research: sources/linux/drivers/media/platform/qcom/iris/iris_vpu4x.c

## Purpose
This file implements VPU4x hardware power sequencing and exports `iris_vpu4x_ops`. It handles efuse-gated VPP/APV domains, hardware clock enable/disable, APV power, NoC LPI/reset sequencing, AHB bridge resets, and generic power-domain hardware mode.

## Important APIs/data structures
Key functions include `iris_vpu4x_genpd_set_hwmode()`, `iris_vpu4x_power_on_apv()`, `iris_vpu4x_power_off_apv()`, `iris_vpu4x_enable_hardware_clocks()`, `iris_vpu4x_disable_hardware_clocks()`, `iris_vpu4x_power_on_hardware()`, `iris_vpu4x_power_off_hardware()`, and `iris_vpu4x_set_hwmode()`. `iris_vpu4x_ops` combines these with VPU35/VPU4x common controller and boot-register helpers.

## Control flow
Power-on reads efuse disable bits, enables the main hardware domain, optional VPP0/VPP1 domains, required clocks, and optional APV domain/clock. Power-off disables genpd hardware mode, powers off optional APV, waits for core idle and NoC LPI, asserts/deasserts NoC reset, resets bridges, disables clocks, and powers down optional VPP domains and main hardware.

## Dependencies
It depends on iopoll, reset, Iris instance/core structures, resource helpers, common VPU functions, and VPU register definitions.

## Integration points
Although not selected by the listed platform data in this subset, it provides the VPU4x operation table for future or other platform descriptors. It shares controller helpers and frequency calculation with VPU35/VPU3x paths.

## Risks
Efuse bits alter which domains/clocks are valid, so every enable/disable path must mirror the same gating. LPI handshake timeouts are logged but cleanup continues. `iris_vpu4x_enc_line_size()` passes `inst->codec` as the standard value, which must match the expected HFI codec constants for line-buffer formulas.

## Test/build signals
Runtime tests should cover all efuse combinations, APV-enabled and APV-disabled paths, VPP0/VPP1-disabled hardware, repeated power cycles, suspend/resume, and encode/decode stream-on after power transitions.
