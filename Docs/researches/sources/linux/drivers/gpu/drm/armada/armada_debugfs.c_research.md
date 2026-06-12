# Research: sources/linux/drivers/gpu/drm/armada/armada_debugfs.c

## Purpose
Adds Armada DRM debugfs entries for inspecting the linear GEM memory manager and per-CRTC LCD register state, with a writable register poke interface for selected CRTC registers.

## Important APIs/Data Structures
- `armada_debugfs_gem_linear_show()` prints `priv->linear` via `drm_mm_print()`.
- `armada_debugfs_crtc_reg_show()` dumps register offsets `0x84` through `0x1c4`.
- `armada_debugfs_crtc_reg_write()` parses `reg mask val` and applies a masked write.
- `armada_drm_crtc_debugfs_init()` creates per-CRTC `armada-regs`.
- `armada_drm_debugfs_init()` creates global `gem_linear`.

## Control Flow
The DRM driver initializes global debugfs entries after registration. Each CRTC late-register hook creates a CRTC-specific register file. Reads dump allocator or register state. Writes to `armada-regs` are accepted only at offset zero, copied from userspace, parsed into three hex/decimal numbers, range/alignment checked, then applied as `(old & ~mask) | (val & mask)`.

## Dependencies
- Linux debugfs, seq_file, uaccess, and ctype/module headers.
- DRM debugfs and printer APIs.
- Armada private device and CRTC structures.

## Integration Points
- `armada_drv.c` calls `armada_drm_debugfs_init()` when debugfs is enabled.
- `armada_crtc.c` calls `armada_drm_crtc_debugfs_init()` from CRTC late registration.
- Uses the DRM minor and CRTC debugfs entry trees.

## Risks
- The writable register interface is powerful and restricted to mode `0600`, but incorrect writes can disrupt live hardware.
- Register dump range is hard-coded and may not cover all useful registers or may include variant-specific gaps.
- Linear allocator output is protected by `linear_lock`; future debugfs additions must preserve that locking.

## Test/Build Signals
- Built only with `CONFIG_DEBUG_FS`.
- Runtime signals are presence of `gem_linear` and per-CRTC `armada-regs` debugfs files and correct masked-write validation errors for bad ranges or input.
