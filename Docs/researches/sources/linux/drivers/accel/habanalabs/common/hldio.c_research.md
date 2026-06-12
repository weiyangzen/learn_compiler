# Research: sources/linux/drivers/accel/habanalabs/common/hldio.c

## Purpose
This file implements HLDIO, a direct NVMe-to-device I/O path intended to move storage data straight into accelerator-visible PCI P2P memory. It validates the storage file handle, translates device virtual addresses into P2P pages, issues synchronous `read_iter` operations, manages P2P region setup/teardown, and gates shutdown against in-flight operations.

## Important APIs and data structures
`struct hl_dio_fd` caches the user-provided file descriptor as a kernel `struct file *` plus a backpointer to the owning context.

`struct hl_direct_io` is the per-request descriptor holding the registered fd, synchronous `kiocb`, bio-vector array, iterator, device VA, offset, length, and I/O direction.

`hl_dio_ssd2hl` is the external entry point for "SSD to HL" transfers. It allocates the request, registers the fd, performs the direct I/O, returns bytes read, and unregisters the fd.

`hl_p2p_region_init` and `hl_p2p_region_fini_all` manage exported PCI P2P memory regions described in `struct hl_p2p_region`.

`hl_dio_start` and `hl_dio_stop` manage the global HLDIO activity gate through an `alloc_percpu` in-flight counter and the `io_enabled` flag.

## Control flow
The request path starts in `hl_dio_ssd2hl`. It allocates `struct hl_direct_io`, fills the device VA/offset/length/type, then calls `hl_dio_fd_register` to resolve the user fd.

`hl_dio_fd_register` performs the environment checks that define the feature envelope: the file must be opened with `O_DIRECT`, expose `read_iter`, not be sparse, and sit on a block device whose underlying disk device advertises PCI P2P DMA support. On success it stores the `struct file *` and context.

`hl_direct_io` performs the transfer. It first enforces 4K alignment for device VA, length, and file offset. It then acquires the I/O path via `hl_dio_get_iopath`, which increments a per-CPU in-flight counter, rechecks `io_enabled`, and holds a context reference. The function allocates a bio-vector array, converts each device VA page into a P2P `struct page *` by calling `hl_dio_va2page` and `hl_mmu_va_to_pa`, builds a `bvec` iterator, and invokes the file’s `read_iter`.

Teardown is explicit: on completion or failure `hl_direct_io` frees the bio-vector array and calls `hl_dio_put_iopath` to drop the context ref and decrement the in-flight counter. `hl_dio_ssd2hl` then unregisters the fd and returns either success with `len_read` or an errno.

Initialization for the backing memory side runs through `hl_p2p_region_init`, which publishes the BAR resource with `pci_p2pdma_add_resource`, allocates P2P memory with `pci_alloc_p2pmem`, and builds a page-pointer array from the allocated region.

Shutdown uses `hl_dio_stop`: it flips `io_enabled` false, waits for `hl_dio_count_io` to reach zero with `hl_poll_timeout_condition`, then frees the percpu counters.

## Dependencies
This file depends on `hldio.h`, the core device/context definitions from `habanalabs.h`, the MMU translator `hl_mmu_va_to_pa`, Linux PCI P2P DMA APIs, block-device/file APIs, and per-CPU accounting helpers.

It requires feature support from `hdev->asic_prop.supports_nvme` and from the platform topology/kernel config assumptions listed at the top of the file, especially `CONFIG_PCI_P2PDMA`, page alignment, and viable PCI peer-to-peer reachability.

## Integration points
The request path integrates storage file operations with accelerator virtual memory. Device VA translation comes from the MMU subsystem, while the actual file read is delegated to the target file’s `read_iter`.

The global `hdev->hldio` state is defined in `hldio.h` and is intended to be initialized by higher-level device lifecycle code elsewhere in the driver.

## Risks
The file explicitly documents a narrow support matrix: no sparse files, read-only flow, page-aligned transfers, and topological dependence on PCI P2P support. Any caller that assumes a general-purpose storage path will hit frequent `-EINVAL` or `-EOPNOTSUPP`.

`hl_direct_io` allocates the bio-vector array with `vzalloc` on the I/O path. Large transfers can therefore become allocation-latency sensitive.

`hl_dio_va2page` relies on MMU translation landing within one of the configured P2P regions; stale region configuration or mismatched virtual mappings produces `NULL` pages and aborts the transfer.

`hl_dio_stop` waits for in-flight I/O to drain but ignores the return value from the timeout macro, so long-running or stuck I/O could leave shutdown with weak observability.

## Test and build signals
The file includes a recent-kernel assumption (`>= 6.9`) and depends on PCI P2P DMA headers and config, so build coverage is configuration-sensitive.

Runtime validation signals include errors for non-`O_DIRECT` fds, missing `read_iter`, sparse files, missing P2P DMA support, bad alignment, VA translation failures, and shutdown refusal to schedule new I/O after `io_enabled` is cleared.

Useful functional checks are: successful aligned `hl_dio_ssd2hl`, rejection of unaligned parameters, stop/start gating behavior, and correct P2P region init/fini under device teardown.
