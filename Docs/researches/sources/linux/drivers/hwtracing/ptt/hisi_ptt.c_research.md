# Research: sources/linux/drivers/hwtracing/ptt/hisi_ptt.c

## Purpose
`hisi_ptt.c` implements the HiSilicon PCIe Tune and Trace driver. It provides sysfs tuning controls, dynamic PCIe trace filters, a perf PMU with AUX buffer output for TLP-header traces, IRQ handling, CPU hotplug migration, and PCI probe setup.

## Important APIs/data structures
- `struct hisi_ptt` is the per-device state from `hisi_ptt.h`.
- Tune sysfs attributes are generated with `HISI_PTT_TUNE_ATTR_COMMON()` and use tuning control/data registers.
- Perf PMU callbacks include `event_init`, `setup_aux`, `free_aux`, `start`, `stop`, `add`, `del`, and `read`.
- Filter descriptors back `root_port_filters` and `requester_filters` sysfs groups, updated by a PCI bus notifier and delayed work.
- Trace DMA buffers are four coherent 4 MiB buffers programmed into device registers.

## Control flow
Probe verifies direct DMA/IOMMU mapping, enables the PCI device, maps BAR 2, sets a 64-bit coherent DMA mask, registers MSI, allocates trace buffers, discovers supported BDF range, initializes filters, registers a PCI notifier, registers the perf PMU, and creates filter attributes. Perf start validates config fields, binds the IRQ to the event CPU, starts AUX output, resets trace DMA, programs trace control, and enables tracing. Interrupts copy a full DMA buffer into the perf AUX area and advance the hardware buffer index. Stop disables tracing, waits for idle, and commits partial data.

## Dependencies
It depends on PCI, MSI, coherent DMA, perf AUX, CPU hotplug, IOMMU domain checks, kfifo, sysfs, workqueues, and register definitions from `hisi_ptt.h`.

## Integration points
Users tune device behavior through PMU sysfs groups and run tracing through perf events. The PCI bus notifier keeps filter lists aligned with hotplugged devices in the managed BDF range.

## Risks
Tracing requires direct DMA mappings; non-identity IOMMU domains are rejected. AUX buffer space must be large and contiguous enough for 4 MiB chunks. Filter updates can overflow the fixed FIFO. CPU teardown must migrate active perf context and IRQ affinity together. Tune operations serialize on one mutex and can time out.

## Test/build signals
Build under `CONFIG_HISI_PTT`. Runtime signals include a `hisi_ptt<sicl>_<core>` PMU, `format`, `tune`, `root_port_filters`, and `requester_filters` sysfs groups, successful perf AUX traces, working MSI interrupts, and correct behavior when traced CPUs go offline.
