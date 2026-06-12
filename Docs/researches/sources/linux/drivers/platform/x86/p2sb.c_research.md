# Research: sources/linux/drivers/platform/x86/p2sb.c

## Purpose
`p2sb.c` provides exported support for discovering the BAR0 memory resource of Intel Primary-to-Sideband (P2SB) devices. P2SB devices are often hidden by firmware, so the driver performs early boot probing, temporarily unhides the bridge when needed, caches its BAR resource, and exposes it through `p2sb_bar()` for other platform drivers.

## Important APIs/Data Structures
The public API is `p2sb_bar(struct pci_bus *bus, unsigned int devfn, struct resource *mem)`, exported GPL-only. Internal state is held in `p2sb_resources[8]`, an array of `struct p2sb_res_cache` keyed by PCI function, plus `p2sb_hidden_by_bios`. CPU matching via `p2sb_cpu_ids` selects Goldmont-specific devfn mappings, including the SPI controller function.

## Control Flow
`fs_initcall_sync(p2sb_fs_init)` calls `p2sb_cache_resources()` after PCI resource assignment. The cache path resolves bus 0/domain 0 by default, rejects non-P2SB devices at the target devfn, locks PCI rescan/removal, reads the P2SBC hide bit, temporarily exposes hidden devices, scans BAR0, caches selected resource fields, removes the temporary PCI device, and hides P2SB again. Later `p2sb_bar()` either returns cached data for BIOS-hidden devices or reads BAR0 from an enumerated PCI device.

## Dependencies
The file depends on PCI core scanning/removal APIs, x86 CPU matching, Intel family IDs, and `linux/platform_data/x86/p2sb.h`. It relies on PCI config-space access to the P2SBC register and on resource validity flags from PCI BAR decoding.

## Integration Points
Consumers call `p2sb_bar()` to find sideband MMIO ranges without owning the hidden PCI device. The early initcall deliberately avoids sysfs rescan deadlocks by caching before userspace-triggered PCI rescans can race temporary P2SB exposure.

## Risks
Temporary unhide/hide logic is sensitive to PCI locking and firmware expectations. Cache validity is per bus device id and PCI function; callers using an unexpected bus or devfn get `-ENODEV`/`-ENOENT`. If firmware leaves P2SB visible, resources are read live instead of cached.

## Test/Build Signals
Build coverage requires the platform x86 P2SB support object and PCI/x86 configuration. Runtime signals include successful `p2sb_bar()` returns on supported Intel Atom/Intel P2SB systems and absence of PCI rescan/remove warnings during boot.
