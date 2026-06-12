# Research: sources/linux/drivers/fpga/dfl-afu.h

## Purpose
- Defines private AFU driver data structures and cross-file helper prototypes for DFL AFU support.
- Serves as the internal contract among AFU main, MMIO region, DMA region, and error-management source files.

## Important APIs/Data Structures
- `struct dfl_afu_mmio_region` models userspace-visible MMIO windows.
- `struct dfl_afu_dma_region` models pinned and DMA-mapped userspace buffers tracked by IOVA.
- `struct dfl_afu` stores region offset state, region count, UMSG count, MMIO region list, and DMA region rbtree.
- Function declarations cover port enable/disable, MMIO region management, DMA region management, and exported error feature ops/groups.

## Control Flow
- The header has no runtime control flow, but it fixes initialization and cleanup sequencing used by the AFU driver: create private AFU state, initialize MMIO/DMA collections, add feature regions, serve ioctls/mmap, and destroy collections.
- Locking expectations are documented for low-level port enable/disable and DMA region operations.

## Dependencies
- Includes Linux MM types and the DFL private header `dfl.h`.
- Assumes UAPI region flag values, feature IDs, and DFL feature-device storage are provided by the broader DFL framework.

## Integration Points
- Included by AFU main, region, DMA-region, and error source files.
- Exposes `port_err_ops`, `port_err_id_table`, and `port_err_group` so the composite AFU driver can register optional error handling.

## Risks
- Struct layout changes affect multiple translation units and userspace-visible behavior indirectly through ioctls and mmap offsets.
- Misdocumented locking can lead to reset, region-tree, or DMA lifetime races.
- Header-level helper prototypes must stay synchronized with composite-object membership in the Makefile.

## Test/Build Signals
- Compile failures in any `dfl-afu` object are the direct signal for declaration drift.
- Runtime validation is indirect through AFU open/release, region ioctls, mmap, DMA mapping, and error sysfs behavior.
