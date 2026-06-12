# Research: sources/linux/drivers/perf/fsl_imx9_ddr_perf.c

## Purpose
`fsl_imx9_ddr_perf.c` implements the perf PMU for NXP i.MX9 DDRC performance monitor blocks. It supports i.MX91/93 V1 filtering and i.MX94/95 V2 filtering, exposes reference and counter-specific DDR events, and manages global/local freeze control, overflow interrupts, and CPU hotplug migration.

## Important APIs/data structures
- `struct imx_ddr_devtype_data` supplies the userspace identifier and AXI filter version.
- `struct ddr_pmu` stores the perf PMU, MMIO base, CPU owner, event slots for 11 counters, active event count, dynamic hotplug state, device type data, IRQ, and IDA instance number.
- Event ABI encodes event and counter selectors in `config`, AXI ID in `config1`, and AXI mask in `config2`.
- Counter 0 is the dedicated 64-bit cycles counter; counters 1-10 are 32-bit event counters with optional counter-specific event allocation.
- `imx93_ddr_perf_monitor_config` and `imx95_ddr_perf_monitor_config` program generation-specific filtered transaction/beat controls.

## Control flow
Probe maps MMIO, allocates and initializes `ddr_pmu`, selects devicetree match data, allocates an ID, creates an `imx9_ddr<N>` PMU name, registers CPU hotplug, requests the IRQ, pins IRQ affinity, and registers the perf PMU. Event init rejects sampling, task events, and mixed hardware PMU groups. Add extracts the event ID and preferred counter, allocates the dedicated cycles counter, a requested counter-specific slot, or a free normal slot, stores the event, programs the appropriate AXI filter generation, and optionally starts. PMU enable/disable operates global freeze and interrupt bits. Event start clears and locally programs the counter; IRQ updates every active event and re-enables the global monitor after hardware freezes on overflow.

## Dependencies
The driver depends on devicetree platform binding, MMIO, platform IRQs, perf core, CPU hotplug, IDA allocation, and i.MX9 DDRC PMU register layouts. It has no external helper module beyond kernel perf/platform APIs.

## Integration points
Compatible strings identify `fsl,imx91-ddr-pmu`, `fsl,imx93-ddr-pmu`, `fsl,imx94-ddr-pmu`, and `fsl,imx95-ddr-pmu`. Sysfs exposes `identifier`, `cpumask`, `events`, and `format`. CPU offline migrates perf contexts and IRQ affinity to another online CPU.

## Risks
- Event encodings combine event and counter fields; malformed aliases or user configs can request counter-specific events on unsuitable counters.
- Filter event `73` has different meanings and registers between V1 and V2 hardware.
- The global PMGC0 freeze/reset sequence is safety-critical for reliable counting after overflow.
- Counter updates clear hardware counters every time, so missed interrupts can undercount.
- Some reference events require external DDRC debug configuration noted only in comments.

## Test/build signals
Build requires platform, OF, IRQ, and perf support. Runtime checks include `imx9_ddr*` event-source registration, correct identifier per compatible, visibility of generation-specific aliases, rejected over-allocation of 11 counters, overflow IRQs updating counts, and CPU hotplug preserving event contexts and IRQ affinity.
