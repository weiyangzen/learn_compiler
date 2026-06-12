# Research: sources/linux/drivers/remoteproc/qcom_q6v5_wcss.c

## Purpose
`qcom_q6v5_wcss.c` is the Qualcomm Hexagon WCSS remoteproc driver for IPQ8074 and QCS404-style wireless subsystems. It loads WCSS firmware, manages QDSP6/SSCAON power-up and power-down sequences, coordinates Q6v5 common IRQ/stop handling, and registers communication/status subdevices.

## Important APIs/Data Structures
`struct wcss_data` describes firmware name, crash SMEM ID, hardware version, reset requirements, SSR/sysmon names, SSCTL ID, remoteproc ops, and whether force-stop is required. `struct q6v5_wcss` contains QDSP6 and RMB mappings, halt regmap offsets, many QCS404 clocks, CX regulator, sysmon, resets, embedded Q6v5 helper, memory carveout, version flags, and GLINK/PDM/SSR subdevices. Two remoteproc ops tables exist: IPQ8074 start/stop/load/get_boot_addr and QCS404 start/stop/load/get_boot_addr/parse_fw.

## Control Flow
`q6v5_wcss_probe()` selects descriptor data, allocates remoteproc, maps MMIO and reserved memory, initializes QCS404 clocks/regulator when needed, acquires resets, initializes Q6v5, adds GLINK/PDM/SSR and optional sysmon subdevices, and registers remoteproc. IPQ8074 `q6v5_wcss_start()` prepares Q6v5, deasserts WCSS/Q6 resets, configures halt/TCSR registers, writes boot vector, runs `q6v5_wcss_reset()`, and waits for ready. QCS404 `q6v5_qcs404_wcss_start()` enables XO/CX, prepares Q6v5, executes a detailed clock/power/reset sequence, writes boot vector, starts execution, and waits for ready. Stop paths optionally request force-stop, then run QCS404 shutdown or IPQ8074 WCSS/Q6 powerdown and unprepare Q6v5.

## Dependencies
The driver depends on Q6v5 common helpers, Qualcomm MDT loader, PIL info, Qualcomm common subdevices, regmap/syscon halt registers, reset, clock, regulator, reserved memory, remoteproc ELF boot address helper, and device-tree resources named `qdsp6`, optional `rmb`, `qcom,halt-regs`, clocks, resets, regulator, memory-region, and Q6v5 IRQs.

## Integration Points
It integrates with remoteproc core through platform-compatible descriptors and with Qualcomm IPC through GLINK/PDM/SSR and optional sysmon. It uses Q6v5 for start-ready, stop, crash IRQ, and panic-like stop behavior. Firmware loading uses `qcom_mdt_load_no_init()` and records PIL info under `"wcnss"`.

## Risks
The snapshot has a duplicated `ret = regmap_update_bits(...)` line in `q6v5_wcss_start()`, which is a build-breaking source issue. Resource cleanup in `q6v5_wcss_remove()` only deinitializes Q6v5 and removes PDM before `rproc_del()`, while probe added GLINK/SSR and maybe sysmon; this is a lifecycle risk if the source is otherwise repaired. The power sequences rely on exact register delays and polling; failures can leave clocks, resets, or regulators imbalanced. `qcom_q6v5_prepare()` return is ignored in the IPQ8074 start path.

## Test/Build Signals
Build should compile both IPQ8074 and QCS404 ops and catch the duplicated statement. Runtime signals include successful halt-reg parsing, boot-vector programming, Q6v5 ready completion, QCS404 clock enable unwinds, WCSS/Q6 powerdown success, and clean subdevice removal. Hardware tests should cover start, stop, restart, force-stop, firmware parse, and coredump registration on QCS404.
