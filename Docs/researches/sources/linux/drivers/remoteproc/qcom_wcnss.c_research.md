# Research: sources/linux/drivers/remoteproc/qcom_wcnss.c

## Purpose
`qcom_wcnss.c` implements the Qualcomm WCNSS wireless connectivity subsystem remoteproc loader. It authenticates and boots WCNSS firmware through SCM PAS, manages PMU/Iris radio setup, power domains/regulators, start/stop IRQs, reserved memory, and SMD/sysmon integration.

## Important APIs/Data Structures
`struct wcnss_data` describes PMU and spare register offsets, optional power-domain names, regulator descriptors, and counts of total and power-domain-backed regulators. `struct qcom_wcnss` stores MMIO pointers, Iris pointer and lock, Q6-like IRQs, optional stop SMEM state/bit, power domains/regulators, start/stop completions, firmware memory mapping, SMD subdev, and sysmon. `wcnss_ops` implements `start`, `stop`, `da_to_va`, `parse_fw`, and `load`.

## Control Flow
`wcnss_probe()` verifies SCM/PAS support, resolves firmware name, allocates remoteproc, maps PMU MMIO and reserved memory, initializes power domains with regulator fallback, initializes regulators, requests required and optional IRQs, acquires stop SMEM state if stop-ack exists, adds SMD/sysmon, probes the Iris child, and registers remoteproc. `wcnss_load()` loads MDT firmware via `qcom_mdt_load()` and records PIL info. `wcnss_start()` locks Iris, enables power domains, regulators, and Iris resources, advertises NV download support, configures PMU Iris clock/reset mode, authenticates/releases reset through SCM PAS, waits for ready IRQ when present, then disables Iris/regulator/domain proxy resources. `wcnss_stop()` optionally asserts the stop bit and waits for stop-ack, then shuts down PAS.

## Dependencies
The driver depends on Qualcomm SCM PAS, MDT loader, PIL info, WCNSS Iris helper, Qualcomm common subdevices, sysmon, SMD, reserved memory, PM domains, regulators, SMEM state, IRQs, and remoteproc. Device-tree resources include PMU memory resource, memory-region, optional `firmware-name`, power domains or legacy supplies, Iris child node, and named IRQs.

## Integration Points
It integrates with `qcom_wcnss_iris.c` through `qcom_iris_probe/enable/disable/remove()` and uses `qcom_wcnss.h` regulator descriptors. It adds an SMD subdevice and sysmon for `"wcnss"` with SSCTL ID `0x13`. It uses SCM PAS ID 6 for authentication and shutdown and reports remoteproc crashes from watchdog/fatal IRQs.

## Risks
The snapshot contains a duplicated `for (i = 0; i < wcnss->num_pds; i++)` line in `wcnss_start()`, which is a source-level build risk. Probe error paths after sysmon creation do not remove the sysmon or SMD subdev if Iris probe or `rproc_add()` fails. PMU configuration uses busy-wait loops without explicit timeout for Iris reset/XO status. The ready IRQ is optional; platforms without it treat PAS authentication as sufficient for start success.

## Test/Build Signals
Build should catch the duplicated loop and verify descriptor initializers in `wcnss_of_match`. Runtime signals include PAS support for WCNSS, successful PMU and memory mapping, power-domain or regulator fallback behavior, Iris child probe, MDT load, optional ready completion, stop-ack completion when present, and crash reporting from watchdog/fatal IRQs.
