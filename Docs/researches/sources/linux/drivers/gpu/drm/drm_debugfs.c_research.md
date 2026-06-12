# Research: sources/linux/drivers/gpu/drm/drm_debugfs.c

## Purpose
`drm_debugfs.c` manages DRM debugfs roots, per-device directories, core debugfs files, per-client directories, and connector/CRTC/encoder debugfs subtrees. It also exposes helpers for drivers to add device debugfs files and for userspace/debug tooling to inspect connectors, EDID overrides, HDMI infoframes, GPU VA mappings, clients, and GEM names.

## Important APIs/Data Structures
- Root/device lifecycle: `drm_debugfs_init_root()`, `drm_debugfs_remove_root()`, `drm_debugfs_dev_init()`, `drm_debugfs_dev_fini()`, `drm_debugfs_dev_register()`.
- File helpers: `drm_debugfs_create_files()`, `drm_debugfs_remove_files()`, `drm_debugfs_add_file()`, `drm_debugfs_add_files()`.
- Client helpers: `drm_debugfs_clients_add()` and `drm_debugfs_clients_remove()`.
- KMS object helpers: `drm_debugfs_connector_add/remove()`, `drm_debugfs_crtc_add/remove()`, `drm_debugfs_encoder_add/remove()`.
- Built-in show callbacks include `name`, `clients`, `gem_names`, GPU VA dump, connector force state, EDID override, VRR range, output bpc, and HDMI infoframes.

## Control Flow
Global init creates `/sys/kernel/debug/dri` and optionally `/sys/kernel/debug/accel`. Device init creates a directory named by `dev->unique`; register adds core files and modeset/atomic debug entries. Connector add creates a per-connector directory with writable `force`, writable `edid_override`, read-only `vrr_range`, read-only `output_bpc`, optional HDMI `infoframes`, and driver-specific files. CRTC add creates a `crtc-N` directory and delegates CRC files to `drm_debugfs_crtc_crc_add()`. Encoder add creates `encoder-N`, bridge parameters, and driver files.

## Dependencies
The file depends on Linux debugfs, seq_file, uaccess, DRM device/minor/file/master/GEM/GPUVM/bridge/EDID/atomic helpers, and internal CRTC declarations. Some entries are conditional on driver feature flags or connector type.

## Integration Points
DRM device registration and unregistration call the root/device/minor lifecycle helpers. Connector, CRTC, and encoder registration paths call the object debugfs add/remove helpers. Drivers can add files through `drm_debugfs_add_file(s)` or object-specific `debugfs_init` callbacks.

## Risks
Debugfs files can remain open while DRM objects are being removed, so lifetime and registration checks are important. Connector force and EDID override writes directly affect probing behavior. HDMI infoframe reads lock either connector infoframe state or mode_config connection state; lock ordering must stay consistent with modeset paths. Debugfs creation failures are mostly non-fatal, which is appropriate but can hide missing diagnostics.

## Test/Build Signals
Build signals include `CONFIG_DEBUG_FS`, optional accel support, and modeset/atomic feature combinations. Runtime checks should confirm directory creation/removal, feature-gated files, connector force parsing, EDID override reset/set, HDMI infoframe file presence, and no use-after-free with open debugfs files during device teardown.
