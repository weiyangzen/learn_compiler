# Research: sources/linux/drivers/remoteproc/qcom_q6v5_adsp.c

## Purpose
`qcom_q6v5_adsp.c` implements a Qualcomm Q6v5 ADSP/CDSP/WPSS peripheral image loader for platforms such as SDM845, QCS404, and SC7280. It loads MDT firmware into a reserved carveout, maps optional IOMMU memory, powers clocks/domains, starts QDSP6 hardware, and registers Qualcomm communication and sysmon subdevices.

## Important APIs/Data Structures
`struct adsp_pil_data` describes SoC-specific firmware names, SSR/sysmon names, SSCTL IDs, clock IDs, power-domain names, IOMMU use, WPSS behavior, auto-boot, and load-state names. `struct qcom_adsp` holds the embedded `struct qcom_q6v5`, clock/reset/MMIO resources, halt regmap offsets, reserved memory, optional IOMMU flag, power-domain list, GLINK/PDM/SSR/sysmon subdevices, and a shutdown function pointer. The `adsp_ops` remoteproc operations provide `start`, `stop`, `da_to_va`, `parse_fw`, `load`, and `panic`.

## Control Flow
`adsp_probe()` selects match data, resolves firmware override, allocates a remoteproc, maps reserved memory, initializes clocks, power domains, resets, and MMIO, initializes the Q6v5 helper, attaches GLINK/PDM/SSR/sysmon subdevices, and calls `rproc_add()`. `adsp_load()` uses `qcom_mdt_load_no_init()` and records PIL info. `adsp_start()` prepares Q6v5, optionally maps the carveout through the IOMMU using SID-derived IOVA, enables XO, power domains, and clocks, writes QDSP6 clock/boot registers, polls boot status, and waits for the Q6v5 ready interrupt. `adsp_stop()` requests graceful stop through Q6v5/sysmon, runs either ADSP or WPSS shutdown sequencing, unmaps IOMMU, and releases proxy resources if handover did not happen.

## Dependencies
The driver depends on common Qualcomm remoteproc helpers, MDT loader, PIL info, SMEM/SMEM state, regmap syscon halt registers, reset, clock, IOMMU, runtime PM power domains, and remoteproc ELF/resource-table helpers. It also depends on platform device-tree properties for memory-region, `qcom,halt-regs`, optional `firmware-name`, clocks, resets, IOMMU, and power domains.

## Integration Points
The driver integrates with remoteproc core through `devm_rproc_alloc()` and `rproc_add()`. It exposes GLINK, PDM, SSR, and sysmon subdevices under the remoteproc. It uses `qcom_q6v5_init()` for common IRQ/stop/handover handling, and its handover callback drops XO and power-domain votes. For IOMMU-enabled ADSPs, firmware resource tables are loaded in `parse_fw`.

## Risks
Boot ordering is sensitive: failing to unwind IOMMU maps, clocks, or power domains correctly can leak resources or leave hardware wedged. The IOMMU mapping uses a SID-derived IOVA from the first `iommus` specifier and assumes the reserved memory size is valid. Shutdown has two distinct paths, and WPSS ignores some poll return values. `qcom_q6v5_wait_for_start()` is called with `msecs_to_jiffies(5 * HZ)`, which mixes milliseconds and jiffies constants and may not be the intended five-second conversion.

## Test/Build Signals
Build should cover `CONFIG_QCOM_Q6V5_ADSP`-style dependencies on Qualcomm SCM/MDT, remoteproc, regmap, IOMMU, reset, and PM domains. Runtime signals include successful reserved-memory mapping, clock/reset acquisition, `qcom,halt-regs` parsing, MDT load, boot FSM completion, ready IRQ completion, sysmon shutdown acknowledgment, and clean removal of sysmon/GLINK/PDM/SSR subdevices.
