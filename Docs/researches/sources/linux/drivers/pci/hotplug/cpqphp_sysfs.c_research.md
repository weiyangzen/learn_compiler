# Research: sources/linux/drivers/pci/hotplug/cpqphp_sysfs.c

## Purpose

Despite the filename, this file implements Compaq hotplug debugfs reporting, not sysfs attributes. It creates a `cpqhp` debugfs directory and one read-only file per controller that dumps free controller resources and resources assigned to slot devices.

## Important APIs/Data Structures

- `cpqhp_initialize_debugfs()`, `cpqhp_shutdown_debugfs()`, `cpqhp_create_debugfs_files()`, and `cpqhp_remove_debugfs_files()` are the public debugfs lifecycle hooks.
- `show_ctrl()` formats controller free `mem_head`, `p_mem_head`, `io_head`, and `bus_head` lists.
- `show_dev()` walks controller slots, resolves each first `pci_func` with `cpqhp_slot_find()`, and formats assigned resource lists.
- `spew_debug_info()` combines controller and device resource sections into a buffer.
- `struct ctrl_dbg` stores the generated snapshot and its size for file operations.
- `debug_ops` implements `.open`, `.llseek`, `.read`, and `.release`.

## Control Flow

Module init in `cpqphp_core.c` calls `cpqhp_initialize_debugfs()` to create the root directory. After each controller probe succeeds, `cpqhp_create_debugfs_files()` creates a file named after the controller PCI device and stores the controller pointer as private data.

Opening the file allocates `ctrl_dbg` and a `MAX_OUTPUT` buffer under `cpqphp_mutex`, fills a point-in-time text dump, and stores it in `file->private_data`. Reads use `simple_read_from_buffer()`, seeks use `fixed_size_llseek()`, and release frees the snapshot. Controller cleanup removes the per-controller dentry, and module cleanup removes the root.

## Dependencies

- Compaq controller, slot, resource, and lookup definitions from `cpqphp.h`.
- Linux debugfs, file operation, user-copy, mutex, and allocation APIs.
- Controller lifetime management in `cpqphp_core.c`.

## Integration Points

- Provides diagnostics for resource allocation state maintained by `cpqphp_pci.c` and `cpqphp_ctrl.c`.
- Per-controller dentries are attached to `ctrl->dentry` so core cleanup can remove them.
- Uses `dev_name(&ctrl->pci_dev->dev)` as the debugfs filename, tying output to the PCI device identity.

## Risks

- Output is generated into a fixed `4 * PAGE_SIZE` buffer using `sprintf()` without explicit remaining-size checks; very long resource lists could overflow if not bounded by the local `index` limits.
- The snapshot walks mutable controller and slot/resource lists with only `cpqphp_mutex`, which does not obviously protect all writers of those lists.
- `show_dev()` only resolves function index 0 per slot, so multifunction devices or subordinate functions may be underrepresented.
- `debugfs_remove(root)` is used instead of recursive removal; correctness depends on per-controller files already being removed.

## Test/Build Signals

- Build signal: requires `CONFIG_DEBUG_FS`-compatible debugfs symbols or stubs and must link with `cpqhp_slot_find()`.
- Runtime signal: after a controller initializes, `/sys/kernel/debug/cpqhp/<pci-device-name>` should be readable.
- Content signal: output should include free memory, prefetchable memory, I/O, bus-number resources, and assigned resources per slot.
- Cleanup signal: controller teardown should remove its debugfs file and clear `ctrl->dentry`.
