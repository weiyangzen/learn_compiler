# Research: sources/linux/drivers/interconnect/qcom/icc-rpm.c

## Purpose
`icc-rpm.c` implements the common Qualcomm SMD RPM interconnect provider for older NoC/BIMC/QNOC hardware. It aggregates tagged bandwidth requests, programs QoS registers, sends master/slave bandwidth votes to RPM, and scales bus clocks.

## Important APIs/Data Structures
The main exported APIs are `qnoc_probe()` and `qnoc_remove()`. Important callbacks are `qcom_icc_set()`, `qcom_icc_pre_bw_aggregate()`, and `qcom_icc_bw_aggregate()`. It uses `struct qcom_icc_provider`, `struct qcom_icc_node`, `struct qcom_icc_qos`, and `struct qcom_icc_desc` from `icc-rpm.h`.

## Control Flow
Probe waits for SMD RPM availability, reads match data, allocates provider data, prepares optional bus and interface clocks, initializes regmap access, creates nodes and links, programs AP-owned QoS registers, registers the provider, and populates child NoC devices. During bandwidth updates, aggregation splits requests by RPM state tag, calculates per-node averages and peaks, derives bus clock rates, sends RPM master/slave votes, and updates RPM-owned or CCF-owned bus clocks with cached-rate suppression.

## Dependencies
The file depends on regmap, platform resources/MMIO, common clock APIs, OF population, SMD RPM send helpers (`qcom_icc_rpm_smd_available()`, `qcom_icc_rpm_smd_send()`, `qcom_icc_rpm_set_bus_rate()`), and the Qualcomm extended translator in `icc-common.c`.

## Integration Points
SMD RPM SoC descriptor files pass `qcom_icc_desc` match data into this probe. The core interconnect framework invokes the provider callbacks. QoS register programming integrates with AP-owned NoC/BIMC/QNOC nodes, while RPM votes integrate with firmware-owned bus masters/slaves.

## Risks
The probe path enables clocks before node/QoS setup because bus accesses may crash otherwise; cleanup must keep clock ordering correct. Some link creation calls are not checked, so graph issues may surface later. Static descriptor nodes store mutable aggregate state and coefficients. `ignore_enxio` intentionally masks some RPM errors for specific platforms, which can hide missing RPM resources.

## Test/Build Signals
Built as part of `icc-smd-rpm.o` under `CONFIG_INTERCONNECT_QCOM_SMD_RPM`. Runtime signals include successful SMD RPM availability, QoS regmap writes, RPM master/slave vote messages, and child NoC population.
