# Research: sources/linux/arch/x86/pci/broadcom_bus.c

## Purpose
This file handles a Broadcom/ServerWorks CNB20LE host-bridge quirk path. When ACPI host-bridge data is unavailable, it reads bus numbers and resource windows directly from bridge config registers and records them as x86 PCI root resources.

## Important APIs/Data Structures
- `cnb20le_res()` reads one CNB20LE host bridge function and creates a `pci_root_info` entry plus resource windows.
- `broadcom_postcore_init()` is the postcore entry point that decides whether the quirk path should run.
- `alloc_pci_root_info()` and `update_res()` from `bus_numa.*` are used to record bus, I/O, and MMIO windows.
- Raw PCI config access uses `read_pci_config*()` from the early x86 PCI layer.

## Control Flow
`broadcom_postcore_init()` first exits if ACPI root information is available, because firmware should be authoritative in that case. If not, it reads bus 0 device 0 vendor/device IDs and checks for the CNB20LE host bridge. On a match, it calls `cnb20le_res()` for functions 0 and 1.

`cnb20le_res()` reads the primary bus span, allocates root info for that bus range, injects legacy IDE I/O ports when the root starts at bus 0, then reads non-prefetchable memory, prefetchable memory, and I/O windows from device-specific config offsets and records each non-empty window with `update_res()`. It finally logs the discovered root-bus aperture information.

## Dependencies
- Optional ACPI availability checks from `linux/acpi.h`.
- DMI/delay/pci/init support from the included Linux headers.
- Early PCI config-space access from `asm/pci-direct.h`.
- Shared root-resource structures and helpers from `bus_numa.h`.

## Integration Points
- Populates `pci_root_infos` for later consumption by the common x86 PCI root-resource path.
- Runs as a `postcore_initcall`, so it contributes topology before generic PCI root scanning.
- Defers entirely to ACPI when firmware root-pointer support exists.

## Risks
- The resource decoding is device-specific and based on observed register layout; if the bridge revision differs, the discovered windows may be wrong.
- Legacy IDE port insertion is admitted to be heuristic, so it is a portability risk.
- The quirk path runs only when ACPI is absent or unusable; if firmware is partially broken rather than fully absent, choosing the wrong source of truth could still produce bad apertures.

## Test/Build Signals
- Build inclusion is controlled by `CONFIG_PCI_CNB20LE_QUIRK`.
- Runtime logs announcing `CNB20LE PCI Host Bridge` and `host bridge window` entries are the main verification signal.
- Correct population of root resources should later surface through the shared x86 PCI root-resource helpers.
