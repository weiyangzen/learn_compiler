# Research: sources/linux/drivers/parisc/hppb.c

## Purpose
`hppb.c` is the HP-PB bus driver for NOVA and K-Class PA-RISC systems. It detects GeckoBoa HP-PB bus converters, records their HPA, reads their forwarded I/O window, and claims that MMIO range through the CCIO resource path.

## Important APIs/Data Structures
- `struct hppb_card` stores the bus converter HPA, claimed MMIO resource, and a linked-list pointer.
- `hppb_card_head` is the static list head used to support multiple detected cards.
- `hppb_probe()` is the parisc driver probe function.
- `IO_IO_LOW` and `IO_IO_HIGH` are offsets into `struct bc_module` used to read the bus range from hardware.

## Control Flow
`hppb_init()` registers a parisc driver matching several BCPORT revisions. Each probe appends or reuses a `struct hppb_card`, stores the device HPA, reads low/high bus-space registers through `gsc_readl()`, sets up a memory resource, calls `ccio_request_resource()`, and logs whether the range was claimed.

## Dependencies
The driver depends on the PA-RISC device framework, GSC MMIO reads, `struct bc_module` layout from architecture headers, Linux resource management, and `ccio_request_resource()` from the CCIO/IOMMU path declared in `iommu.h`.

## Integration Points
It participates in early parisc bus discovery through `arch_initcall()`. The claimed MMIO resource documents and protects HP-PB bus space for other drivers. It does not create a Linux bus type or enumerate child devices directly in this file.

## Risks
The linked list has no removal path and uses boot-time allocation only. Probe returns success even if `ccio_request_resource()` fails; it logs the failure but keeps the card record. The `while(card->next)` style and global head are simple but not concurrency-oriented.

## Test/Build Signals
Build requires the HP-PB parisc IDs and CCIO helpers. Runtime signals include "Found GeckoBoa" logs with a valid `%pR` range and expected resource ownership in `/proc/iomem` on supported E/K-class systems.
