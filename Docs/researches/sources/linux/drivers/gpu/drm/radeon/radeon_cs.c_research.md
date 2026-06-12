# Research: sources/linux/drivers/gpu/drm/radeon/radeon_cs.c

## Purpose
This file implements Radeon command submission parsing and ioctl handling. It copies userspace command-stream chunks, resolves relocation buffers, validates buffer placement, selects the execution ring, parses or patches indirect buffers, synchronizes dependencies, schedules IBs, and returns fences or parser errors to userspace.

## Important APIs/Data Structures
- `radeon_cs_parser_init()` imports `struct drm_radeon_cs` chunks, records IB/reloc/flags/const-IB chunks, and selects ring and VM mode.
- `radeon_cs_parser_relocs()` converts userspace relocation entries into `struct radeon_bo_list` entries, assigns domains/priorities, handles userptr/dma-buf restrictions, validates BOs, and builds VM BO lists when needed.
- `radeon_cs_get_ring()` maps userspace ring IDs and priority into Radeon internal ring indices.
- `radeon_cs_ib_chunk()` parses non-VM IBs, synchronizes reservations, notes UVD/VCE use, and schedules the IB.
- `radeon_bo_vm_update_pte()`, `radeon_cs_ib_vm_chunk()`, and `radeon_cs_ib_fill()` support VM command submissions and direct IB upload/fill.
- `radeon_cs_ioctl()` is the DRM ioctl entry point; `radeon_cs_parser_fini()` releases parser resources and attaches fences on success.
- `struct radeon_cs_parser`, `struct radeon_cs_chunk`, `struct radeon_cs_buckets`, `struct radeon_bo_list`, `struct drm_radeon_cs_reloc`, `struct drm_exec`, and Radeon IB/fence/sync structures carry the submission state.

## Control Flow
The ioctl initializes parser state with the device and file, copies chunk descriptors and non-deferred chunk data from userspace, validates flags and ring support, parses relocations, allocates and fills IBs, and then takes either the legacy parse path or VM parse path depending on `RADEON_CS_USE_VM`. On success it schedules the work and writes fence data back through the ioctl payload; on error it routes lockup cases through GPU reset handling and finalizes with cleanup.

Relocation parsing uses bucket lists to preserve stable ordering within priorities while placing higher-priority write and special UVD buffers earlier for validation. It rejects CPU domains, forces userptr buffers into GTT under `mmap_read_lock()`, prevents dma-buf shared objects from moving into VRAM, validates the list with TTM/DRM exec, and later syncs each reservation into the IB sync object.

Finalization sorts validated buffers by size before fence attachment to influence LRU eviction order, releases GEM references, frees chunk/reloc/VM memory, finalizes `drm_exec`, and frees allocated IBs. Packet helpers at the end provide parser utilities for identifying packet boundaries and NOPs.

## Dependencies
This file depends on DRM ioctl/file/GEM lookup APIs, Linux user-copy and list-sort helpers, Radeon BO/TTM validation, VM, IB, ring, fence, sync, UVD/VCE usage accounting, command parser callbacks, PCI AGP capability checks, and Radeon trace/debug infrastructure. It assumes ring-specific parser and IB parser callbacks are installed by ASIC code.

## Integration Points
Userspace submits work through the Radeon CS ioctl into this file. Buffer validation integrates with GEM handles, TTM placement, dma-resv fences, userptr locking, and VM page-table updates. Ring selection connects command submission to graphics, compute, DMA, UVD, and VCE rings. GPU lockup recovery hooks into Radeon reset handling, while final fences integrate with buffer reservations and userspace synchronization.

## Risks
Malformed userspace chunks can fail during copy, zero-length IB/flag chunks, invalid ring selection, missing VM support, or unsupported domains. Relocation length assumes four dwords per entry, so ABI consistency matters. Userptr submissions require holding the mmap lock across validation. dma-buf shared buffers cannot be moved to VRAM, which may reject otherwise valid-looking submissions. Incorrect parser callbacks or VM flags can allow invalid packets or reject legal workloads. Error paths must release all GEM and IB resources even after partial initialization.

## Test/Build Signals
Build signals include DRM GEM, TTM BO validation, VM, fence/sync, user-copy, list-sort, and all Radeon ring parser symbols. Runtime signals include successful graphics/DMA/UVD/VCE submissions, expected `-EINVAL` for invalid domains or rings, stable fence writeback, no GEM reference leaks on failed reloc lookup, correct GPU reset behavior after lockups, and passing command-stream parser tests for VM and non-VM paths.
