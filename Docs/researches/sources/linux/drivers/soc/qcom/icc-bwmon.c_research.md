# Research: sources/linux/drivers/soc/qcom/icc-bwmon.c

## Purpose
This driver programs Qualcomm interconnect bandwidth monitor hardware and adjusts bandwidth OPP votes according to measured traffic thresholds.

## Important APIs/Data Structures
`struct icc_bwmon_data` holds per-compatible sample period, count unit, threshold counts, quirks, regmap configs, and reg fields. `struct icc_bwmon` stores device state, allocated regmap fields, IRQ, and min/current/target/max bandwidth values. Register field arrays and regmap configs describe BWMON v4 and v5 variants, including separate global IRQ registers on MSM8998 and offset global registers on SDM845 CPU BWMON.

## Control Flow
Probe allocates state, initializes MMIO regmaps and regmap fields, reads the IRQ, loads the OPP table, finds min/max bandwidth OPPs, disables hardware, requests a shared threaded IRQ, and starts monitoring. `bwmon_start()` clears counters, programs sample window and initial thresholds, sets zone actions/counts, clears IRQs, and enables monitor interrupts. The hard IRQ reads status and zone max data, computes target kbps, disables the monitor, and wakes the thread. The thread selects an OPP, reprograms high/medium thresholds, restarts monitoring, traces the update, and applies a new OPP if bandwidth changed.

## Dependencies
The driver depends on platform MMIO resources, IRQs, regmap MMIO, PM OPP bandwidth APIs, interconnect-related OPP tables, and tracepoints from `trace_icc-bwmon.h`. Kconfig selects `PM_OPP` and `REGMAP_MMIO`.

## Integration Points
Device-tree compatibles select data for `qcom,msm8998-bwmon`, `qcom,sdm845-bwmon`, `qcom,sdm845-llcc-bwmon`, `qcom,sc7280-llcc-bwmon`, and legacy CPU BWMON compatibles. The driver integrates with OPP bandwidth votes by calling `dev_pm_opp_set_opp()` for the BWMON device.

## Risks
Hardware ordering is delicate: counter clear, local IRQ clear, and global IRQ clear use force writes and comments document ordering requirements. Shared IRQs require manual `request_threaded_irq()` and `free_irq()` so handlers do not run after remove disables hardware. Incorrect OPP tables or count units produce wrong bandwidth votes. Zone 2 spurious interrupts are explicitly ignored, possibly losing some measurement information.

## Test/Build Signals
Build with `CONFIG_QCOM_ICC_BWMON=y/m`. Runtime tests should confirm regmap initialization for each compatible, IRQ handling under load, OPP bandwidth changes, trace events, shared IRQ cleanup, and correct behavior of quirked force-clear/global-IRQ variants.
