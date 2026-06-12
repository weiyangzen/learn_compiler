# Research: sources/linux/drivers/remoteproc/qcom_q6v5_pas.c

## Purpose
`qcom_q6v5_pas.c` implements the Qualcomm Peripheral Authentication Service remoteproc driver for many ADSP, CDSP, SLPI, MPSS, WPSS, NSP, and GPDSP variants. It delegates image authentication/reset and shutdown to SCM PAS while handling reserved memory, optional DTB firmware, power resources, minidumps, memory assignment, and Qualcomm subdevices.

## Important APIs/Data Structures
`struct qcom_pas_data` is the per-compatible descriptor with crash SMEM ID, firmware names, PAS IDs, lite PAS IDs, minidump ID, auto-boot, decrypt-shutdown behavior, proxy power domains, load-state, SSR/sysmon names, SSCTL ID, optional SMEM host ID, and reserved-memory assignment parameters. `struct qcom_pas` stores runtime resources: embedded Q6v5 helper, clocks, regulators, proxy power domains, PAS contexts, firmware handles, main/DTB memory regions, region assignment ownership, GLINK/SMD/PDM/SSR/sysmon subdevices, and minidump metadata. Remoteproc ops are regular PAS ops plus minidump ops with `.coredump`.

## Control Flow
`qcom_pas_probe()` verifies SCM availability, resolves firmware names, chooses minidump ops when needed, allocates remoteproc, detects IOMMU presence, maps reserved memory, assigns additional memory regions if requested, initializes clocks/regulators/power domains, initializes Q6v5, adds subdevices, allocates SCM PAS contexts, and calls `rproc_add()`. `qcom_pas_load()` stores the firmware pointer for start and may load/authenticate a separate DTB image metadata path. `qcom_pas_start()` prepares Q6v5, enables proxy power domains, clocks, and regulators, maps IOMMU carveouts when present, authenticates optional DTB, loads main MDT metadata into the PAS context, records PIL info, authenticates/releases reset through SCM, waits for Q6v5 ready, releases PAS metadata, and drops the temporary firmware pointer. `qcom_pas_stop()` requests graceful stop, shuts down PAS IDs, optionally retries decrypt-shutdown, unmaps carveouts, unprepares Q6v5, performs handover cleanup if needed, and may bust a remote SMEM hwspinlock.

## Dependencies
The driver depends on Qualcomm SCM PAS APIs, MDT loader PAS context support, Q6v5 common lifecycle, PIL info, Qualcomm common subdevices, reserved memory, IOMMU, clocks, regulators, runtime PM power domains, SMEM, and remoteproc core/coredump. The large `of_device_id` table maps many Qualcomm compatibles to descriptor data.

## Integration Points
PAS is the generic secure-loader integration point for newer Qualcomm remote processors. It registers GLINK, SMD, PDM, SSR, and sysmon subdevices based on descriptor names. It shares Q6v5 IRQ/stop/load-state behavior with other drivers. Minidump-capable descriptors use Qualcomm minidump collection with a custom segment-copy routine over the mapped carveout.

## Risks
The snapshot contains an extra closing brace immediately after `qcom_pas_unprepare()`, which is a direct build risk. Runtime risks include PAS metadata lifetime across load/start/unprepare, IOMMU map/unmap balance for main and DTB carveouts, memory assignment ownership restoration, decrypt-shutdown polling behavior, and descriptor correctness across many compatibles. `qcom_pas_stop()` overwrites `ret` across main PAS shutdown, DTB shutdown, and SMEM hwspinlock busting, so final error reporting may represent the last operation rather than the first failure.

## Test/Build Signals
Build should verify the source parses and all descriptor initializers match `struct qcom_pas_data`. Runtime signals include SCM availability, successful PAS context allocation, reserved-memory mapping, optional resource-table retrieval through SCM for IOMMU remotes, Q6v5 ready IRQ completion, minidump segment collection, power-domain attach/detach balancing, and shutdown behavior on decrypting modems.
