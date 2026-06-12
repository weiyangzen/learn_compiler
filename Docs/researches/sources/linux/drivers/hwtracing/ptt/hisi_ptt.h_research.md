# Research: sources/linux/drivers/hwtracing/ptt/hisi_ptt.h

## Purpose
`hisi_ptt.h` defines register offsets, bit fields, constants, and core data structures for the HiSilicon PCIe Tune and Trace driver.

## Important APIs/data structures
- Register macros describe tuning, trace DMA address, trace control/status/interrupt, device range, and location registers.
- PMU config masks define filter, direction, type, and format fields.
- `struct hisi_ptt_trace_ctrl` stores current perf trace session state.
- `struct hisi_ptt_filter_desc` and `struct hisi_ptt_filter_update_info` model dynamic trace filters.
- `struct hisi_ptt_pmu_buf` wraps a mapped perf AUX buffer.
- `struct hisi_ptt` aggregates PMU, PCI, MMIO, IRQ, filters, locks, delayed work, and FIFO state.

## Control flow
The header has no executable flow. `hisi_ptt.c` uses these definitions throughout probe, perf callbacks, sysfs tuning, filter hotplug, IRQ handling, and CPU hotplug.

## Dependencies
It includes Linux PCI, perf, kfifo, notifier, workqueue, spinlock, mutex, cpumask, and list APIs. The constants must match HiSilicon PTT hardware.

## Integration points
`hisi_ptt.c` includes this header as its local contract. The PMU config masks become user-visible through `format` sysfs attributes, while register constants define the hardware programming ABI.

## Risks
Incorrect masks or register offsets can misprogram trace filters, buffer addresses, or interrupts. Fixed buffer counts/sizes affect perf AUX expectations. The root-port mask derivation macro assumes the encoded PCIe core port ID layout.

## Test/build signals
Compilation of `hisi_ptt.c` validates structures and masks. Runtime validation should confirm sysfs `format` fields match the masks here and trace buffers/interrupt status registers behave according to the defined offsets.
