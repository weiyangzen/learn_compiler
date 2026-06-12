# Research: sources/linux/drivers/reset/reset-qcom-aoss.c

## Purpose
This file implements the Qualcomm AOSS reset controller for SDM845 always-on subsystem reset lines.

## Important APIs/data structures
`struct qcom_aoss_reset_map` maps reset IDs to register offsets. `struct qcom_aoss_desc` describes a reset table and count. `struct qcom_aoss_reset_data` stores MMIO base, descriptor, and reset-controller device.

## Control flow
Probe selects descriptor data from OF, maps the MMIO resource, initializes the reset controller, and registers it. Assert writes `1` to the reset register, deassert writes `0`, and reset performs assert then deassert.

## Dependencies
The driver depends on platform bus, OF matching, MMIO accessors, and reset-controller APIs.

## Integration points
The OF compatible is `qcom,sdm845-aoss-cc`. The reset table covers modem, Venus, ADSP, GPU, camera, wireless, display, and related AOSS-managed reset lines.

## Risks
The register offsets are hard-coded per SDM845 descriptor. There is no polling or status operation, so reset completion is assumed after writes.

## Test/build signals
Built by `CONFIG_RESET_QCOM_AOSS`. Probe requires a matching OF node, descriptor data, one MMIO resource, and reset-controller registration.
