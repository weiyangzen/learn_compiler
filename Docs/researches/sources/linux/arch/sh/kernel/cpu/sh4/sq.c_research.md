# Research: sources/linux/arch/sh/kernel/cpu/sh4/sq.c

## Purpose
This file implements the SH-4 store-queue mapping API, including kernel APIs to map/unmap physical memory through the store-queue window, flush ranges, and a sysfs interface for per-CPU inspection and manual mapping control.

## Important APIs/data structures
- `struct sq_mapping`: tracks one active store-queue mapping with physical address, SQ virtual address, size, name, and linked-list node.
- Public APIs `sq_flush_range()`, `sq_remap()`, and `sq_unmap()`.
- Internal helpers `__sq_remap()`, `sq_mapping_list_add()`, and `sq_mapping_list_del()`.
- Sysfs plumbing: `mapping_show()`, `mapping_store()`, `sq_sysfs_attrs`, `sq_interface`, and per-CPU `sq_kobject[]`.

## Control flow
- `sq_api_init()` allocates the mapping cache and bitmap, then registers a CPU-subsystem interface that creates per-CPU `sq` sysfs nodes.
- `sq_remap()` validates size/alignment, allocates an `sq_mapping`, reserves SQ bitmap space, maps the requested physical region into the SQ window via `__sq_remap()`, logs success, and links the mapping.
- `sq_unmap()` finds a mapping by SQ virtual address, releases the bitmap region, tears down the VM area, unlinks the mapping, and frees the descriptor.
- Sysfs `mapping_show()` lists active mappings; `mapping_store()` allows users to request or release mappings by text commands.
- `sq_api_exit()` unregisters the interface and frees global resources.

## Dependencies
- SH store-queue address-space definitions from `<cpu/sq.h>`.
- VM area management, bitmap allocation, slab cache APIs, sysfs/kobject infrastructure, and CPU subsystem interfaces.
- `CONFIG_SH_STORE_QUEUES` controls whether this file is built.

## Integration points
- Kernel users can call the exported SQ APIs directly.
- Userspace or debug tooling can interact through the per-CPU sysfs nodes created by `sq_dev_add()`.
- The file plugs into CPU device enumeration via `subsys_interface_register()`.

## Risks
- Incorrect mapping teardown can leak SQ slots or VM areas.
- User-triggered sysfs mapping changes make input validation and lifetime handling important.
- Concurrency is partly managed by a spinlock for the list, but the broader mapping lifecycle spans VM and bitmap state and is still delicate.

## Test/build signals
- Build signal is successful compilation only when store-queue support is enabled.
- Runtime validation should exercise map/unmap, sysfs inspection, and actual store-queue I/O paths.
- Regressions may appear as mapping leaks, sysfs errors, or device-specific DMA/write anomalies.

