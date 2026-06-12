# Research: sources/linux/arch/powerpc/kernel/eeh_cache.c

## Purpose
Maintains a fast interrupt-safe lookup cache from MMIO/PIO address ranges to `eeh_dev` instances so EEH detection can map failing reads back to the owning PCI device quickly.

## Important APIs/data structures
- `struct pci_io_addr_range`: RB-tree node holding address range, `eeh_dev`, `pci_dev`, and resource flags.
- Global cache root `pci_io_addr_cache_root` with `rb_root` and spinlock.
- Public APIs: `eeh_addr_cache_get_dev()`, `eeh_addr_cache_insert_dev()`, `eeh_addr_cache_rmv_dev()`, `eeh_addr_cache_init()`, and `eeh_cache_debugfs_init()`.

## Control flow
- Device insertion walks the first seven BAR-style resources of a PCI device and inserts valid MMIO/PIO ranges into the RB tree.
- Lookup takes the spinlock, descends the RB tree by range, and returns the associated `eeh_dev`.
- Removal scans the tree repeatedly and erases every node belonging to the target device.
- Debugfs show support prints the current cache contents under the same lock.

## Dependencies
- Depends on PCI resource APIs, `pci_dev_to_eeh_dev()`, RB-tree support, spinlocks, slab allocation, and the architecture debugfs directory.

## Integration points
- Used directly by `eeh_check_failure()` in `eeh.c`.
- Populated and drained from EEH device probe/removal paths.

## Risks
- Overlapping BAR ranges only emit a warning and reuse the existing node; that avoids corruption but can hide ambiguous ownership bugs.
- Removal is intentionally expensive and restart-based, which is fine for hotplug but unsuitable for hot-path use.

## Test/build signals
- Build signal is successful linkage with EEH core and debugfs support.
- Runtime signals include correct device attribution for failing MMIO addresses and sensible `eeh_address_cache` debugfs output.
