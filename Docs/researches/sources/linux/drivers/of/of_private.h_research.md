# Research: sources/linux/drivers/of/of_private.h

## Purpose
`of_private.h` is the private contract shared by OF implementation files. It declares subsystem globals, internal helpers, compile-time stubs, transaction macros, reserved-memory constants, early FDT hooks, DMA/address internals, and debugging utilities not meant as public driver APIs.

## Important APIs/Data Structures
- Constants: `FDT_ALIGN_SIZE`, `MAX_RESERVED_REGIONS`, root cell defaults, `OF_PHANDLE_ILLEGAL`, `OF_MAX_ADDR_CELLS`, and address-count validation macros.
- `struct alias_prop` represents one `/aliases` entry in `aliases_lookup`.
- Shared globals: `of_mutex`, `devtree_lock`, `aliases_lookup`, `of_kset`.
- Dynamic internals: `of_property_notify()`, `of_node_release()`, changeset apply/revert internals, `__of_prop_dup()`, `__of_prop_free()`, `__of_node_dup()`, `__of_add_property()`, `__of_remove_property()`, `__of_update_property()`, `__of_detach_node()`.
- Sysfs internals: `of_node_is_attached()`, `__of_add_property_sysfs()`, `__of_remove_property_sysfs()`, `__of_update_property_sysfs()`, `__of_attach_node_sysfs()`, `__of_detach_node_sysfs()`.
- Early/FDT internals: `__unflatten_device_tree()`, `of_alias_scan()`, `fdt_scan_reserved_mem()`, `fdt_scan_reserved_mem_late()`, `of_fdt_device_is_available()`.
- DMA/IRQ/address internals: `of_irq_parse_imap_parent()`, `of_dma_get_range()`, `__of_get_dma_parent()`, `of_dump_addr()`, `__of_address_resource_bounds()`.

## Control Flow
The header controls build-time behavior by replacing unavailable feature implementations with static inline no-ops or safe defaults. When dynamic OF is disabled, property notifications do nothing. When OF kobject/sysfs support is disabled, sysfs mutation hooks become no-ops. When OF address/DMA support is disabled, DMA range lookup returns `-ENODEV` and the DMA parent fallback is the normal parent node.

## Dependencies
The header assumes public OF structures, list heads, mutexes, ksets, raw spinlocks, endian helpers, and KUnit forward declarations. It is included by the OF implementation files in this subset, binding them to a common internal ABI.

## Integration Points
All listed implementation files use this header to share private state without exporting it as a stable public API. It is the link between `base.c`, `dynamic.c`, `kobj.c`, `fdt.c`, `fdt_address.c`, `irq.c`, `device.c`, `of_reserved_mem.c`, and KUnit tests.

## Risks
Because this is a private ABI, signature changes require coordinated edits across many OF files. The inline stubs can hide feature absence, so callers must understand when operations silently become no-ops. The unlocked helper comment is important: double-underscore tree functions assume the caller owns locking or operates on detached trees. Address macros enforce hard limits that early translators rely on for stack-buffer safety.

## Test/Build Signals
Build matrix coverage is the main signal: different combinations of `CONFIG_OF_DYNAMIC`, `CONFIG_OF_KOBJ`, `CONFIG_OF_OVERLAY`, `CONFIG_OF_UNITTEST`, `CONFIG_OF_ADDRESS`, `CONFIG_HAS_DMA`, and `CONFIG_KUNIT` select different declarations and stubs. KUnit imports `__of_address_resource_bounds()` through the exported-for-testing namespace when enabled.
