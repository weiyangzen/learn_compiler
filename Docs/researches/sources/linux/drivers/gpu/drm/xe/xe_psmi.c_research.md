# Research: sources/linux/drivers/gpu/drm/xe/xe_psmi.c

## Purpose
`xe_psmi.c` provides optional PSMI capture-buffer support. It allocates pinned, physically contiguous VRAM-backed GEM objects for capture tools and exposes the selected regions, buffer size, and physical addresses through debugfs.

## Important APIs/Data Structures
- `xe_psmi_init()` registers device-managed cleanup when PSMI is enabled.
- `xe_psmi_debugfs_register()` creates `psmi_capture_addr`, `psmi_capture_region_mask`, and `psmi_capture_size` debugfs files.
- `xe->psmi.region_mask` selects VRAM memory regions.
- `xe->psmi.capture_obj[]` stores per-region capture BOs.
- `psmi_resize_object()` frees existing buffers and allocates new pinned buffers for selected regions.

## Control Flow
PSMI is gated by configfs. Initialization only registers cleanup if enabled. Debugfs registration creates files under the primary DRM minor. Users first set a non-system memory-region mask, then write a capture size. Size writes free existing buffers, allocate one pinned VRAM BO per selected region, and roll back on allocation failure. Address reads print each allocated region id and the pinned BO physical address. Region-mask writes are rejected when buffers already exist.

## Dependencies
This file depends on Linux debugfs/seq_file helpers, Xe BO creation/pinning/address helpers, device types, and configfs PSMI enablement.

## Integration Points
- Configfs controls whether PSMI support is enabled for a PCI device.
- Debugfs is the user interface consumed by external PSMI tooling.
- BO and VRAM region management provide contiguous pinned memory and late restore flags.
- Device-managed cleanup frees capture BOs at teardown.

## Risks
- System memory is deliberately unsupported; bit 0 in the region mask returns `-EOPNOTSUPP`.
- Size is not checked for power-of-two in this file even though comments say the caller should provide one.
- Region-mask changes are blocked while buffers exist, so user tools must set size to zero before changing regions.
- Physical address exposure through debugfs is powerful and depends on PSMI being explicitly enabled.

## Test/Build Signals
- Build coverage validates debugfs attributes and BO helper usage.
- Runtime validation is enabling PSMI through configfs, creating debugfs files, setting a valid VRAM mask/size, reading addresses, resizing to zero, and teardown cleanup.
