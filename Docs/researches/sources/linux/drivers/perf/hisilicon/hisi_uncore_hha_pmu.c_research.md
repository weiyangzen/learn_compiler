# Research: sources/linux/drivers/perf/hisilicon/hisi_uncore_hha_pmu.c

## Purpose
`hisi_uncore_hha_pmu.c` implements HiSilicon Hydra Home Agent uncore PMU support. It exposes HHA events, optional v2 filters for source ID, trace tag, and data-source socket selection, and provides HHA-specific operations to the shared HiSilicon uncore PMU framework.

## Important APIs/data structures
- HHA register definitions include performance control, event control/type, source ID control, data source control, interrupt mask/status/clear, version, and counter registers.
- Event filter extractors parse `srcid_cmd`, `srcid_msk`, `tracetag_en`, and `datasrc_skt` from `config1`.
- V1 hardware has 16 48-bit counters and a larger legacy event table; v2 hardware has eight 64-bit counters and v2-specific event/filter groups.
- `hisi_uncore_hha_ops` includes optional `enable_filter` and `disable_filter` callbacks in addition to normal uncore operations.

## Control flow
Probe initializes topology, requiring SCCL ID and index ID, with `_UID` fallback for older BIOS when `idx-id` is missing. It maps MMIO, reads the version, initializes IRQ, selects v1 or v2 counter metadata and attribute groups, registers CPU hotplug, initializes the common PMU, and registers a `hisi_sccl<hha_sccl>_hha<idx>` PMU. During event start through the shared framework, HHA filter callbacks set trace tag, data-source socket, and source ID controls if `config1` is nonzero; stop clears those fields.

## Dependencies
The driver depends on ACPI IDs `HISI0243` and `HISI0244`, ACPI `_UID` fallback, platform MMIO/IRQ resources, shared `hisi_uncore_pmu` code, CPU hotplug, and perf core.

## Integration points
It integrates with common HiSilicon uncore sysfs groups for cpumask and identifier and uses the shared ISR/lifecycle. Userspace sees v1 or v2 event aliases and format fields based on hardware version read from `HHA_VERSION`.

## Risks
- Filter registers are global to the HHA block, so concurrent filtered events require the shared framework to serialize compatible scheduling correctly.
- `_UID` fallback preserves older BIOS behavior but can mask firmware property problems.
- Event type register packing differs with 16 counters; shifts must not corrupt neighboring event selectors.
- Counter width and counter count change across versions, affecting event capacity and overflow math.

## Test/build signals
Build requires `CONFIG_HISI_PMU`. Runtime signals include ACPI enumeration, `hisi_sccl*_hha*` PMUs, correct v1/v2 event and format visibility, working source-ID/trace-tag/data-source filters on v2, shared interrupt updates, and context migration on CPU hotplug.
