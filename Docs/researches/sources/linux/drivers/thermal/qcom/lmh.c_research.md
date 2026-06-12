# Research: sources/linux/drivers/thermal/qcom/lmh.c

## Purpose
`lmh.c` initializes Qualcomm Limits Management Hardware for CPU thermal/current mitigation and exposes an IRQ domain so another driver, typically cpufreq, can handle LMH throttling interrupts.

## Important APIs and Data Structures
`struct lmh_hw_data` holds the MMIO base, child IRQ domain, and parent IRQ. `lmh_irq_chip` implements enable/disable by clearing the DCVS interrupt register and toggling the parent IRQ. `lmh_irq_ops` maps the single child interrupt. Probe programs firmware thresholds through `qcom_scm_lmh_dcvsh()` and optionally enables LMH algorithms.

## Control Flow
Probe waits for SCM availability, maps registers, resolves the first `cpus` phandle to a CPU ID, reads high/low/arm temperature properties, maps CPU IDs 0 and 4 to LMH cluster node IDs, verifies DCVSH firmware support, optionally enables current/reliability/BCL/thermal algorithms for SDM845, programs thermal thresholds, creates a one-entry IRQ domain, disables parent IRQ auto-enable, and requests the parent IRQ. The parent handler finds child IRQ 0 and calls `generic_handle_irq()`.

## Dependencies
The driver depends on platform MMIO, OF CPU phandles, IRQ domains/chips, Qualcomm SCM firmware APIs, and DT properties for LMH thermal thresholds.

## Integration Points
Device tree compatibles include `qcom,sc8180x-lmh`, `qcom,sdm845-lmh`, and `qcom,sm8150-lmh`. The cpufreq side can map the child IRQ and enable it when ready. SCM firmware owns the actual LMH algorithm state and threshold programming.

## Risks
CPU-to-cluster mapping is hard-coded for CPU IDs 0 and 4, with comments noting SDM845 assumptions. Firmware call failures abort probe for required thermal setup but only log some optional algorithm enable failures. The IRQ domain has one hardware IRQ, so downstream users must agree on that mapping. The parent IRQ is disabled until the child consumer enables it.

## Test and Build Signals
Build coverage requires `CONFIG_QCOM_LMH` and SCM support. Runtime success includes successful SCM threshold programming, a created IRQ domain, and cpufreq receiving child IRQ events. Failure signals include `-EPROBE_DEFER` for unavailable SCM, missing threshold properties, wrong CPU ID, missing DCVSH support, IRQ-domain creation errors, and request-IRQ failure.
