# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_dev_mgr.c

## Purpose
This file maintains the global registry of live QAT devices. It assigns accelerator IDs, tracks VF fake/real ID mappings, supports lookup by PCI device or ID, exposes device-count queries, and keeps a refcount-plus-module-ref model for “device in use” tracking.

## Important APIs/Data Structures
Important data structures are the global `accel_table`, `vfs_table`, `id_map[]`, and `vf_id_map`. Key APIs are `adf_devmgr_add_dev()`, `adf_devmgr_rm_dev()`, `adf_devmgr_pci_to_accel_dev()`, `adf_devmgr_get_dev_by_id()`, `adf_devmgr_get_num_dev()`, `adf_dev_get()`, and `adf_dev_put()`.

## Control Flow
Add/remove paths update the global lists and ID maps under `table_lock`, with extra VF-specific bookkeeping to preserve host-visible fake ID numbering. Lookup helpers translate fake VF IDs back to real IDs when needed. The refcount helpers also manage the module reference when a device first becomes busy or becomes idle again.

## Dependencies
It depends on the common driver/core definitions and shared config constants.

## Integration Points
It is the identity and lifetime backbone for every family driver, the userspace control path, anti-rollback lookup, and AER/restart logic.

## Risks
The main risks are stateful VF numbering logic and pointer lifetime after lookups. Mistakes here affect enumeration, management tooling, and safety checks throughout the stack.

## Test/Build Signals
Signals are exported symbols, sane device counts, stable lookup behavior, and correct busy/reset checks. There are no self-tests.
