# Research: sources/linux/drivers/gpu/drm/vkms/vkms_drv.c

## Purpose
Provides VKMS module lifecycle, DRM driver definition, atomic commit/check glue, mode configuration, default device creation from module parameters, configfs registration, and device create/destroy helpers.

## Important APIs/Data Structures
Defines module parameters `enable_cursor`, `enable_writeback`, `enable_overlay`, `enable_plane_pipeline`, and `create_default_dev`. Uses `struct vkms_config`, `struct vkms_device`, the DRM driver object, mode config funcs/helpers, and exported `vkms_create`/`vkms_destroy`.

## Control Flow
Module init registers configfs, optionally creates a default config from module parameters, creates the DRM device, and stores the default config. `vkms_create` creates a faux device, opens a devres group, allocates a managed DRM device, stores config linkage, sets DMA mask, initializes vblank count from config CRTC count, initializes modeset/output state, registers config debugfs, registers the DRM device, and starts DRM clients. `vkms_destroy` unregisters DRM, shuts down atomic state, releases devres, destroys the faux device, and clears `config->dev`. Module exit unregisters configfs and destroys/frees the default config.

## Dependencies
Depends on Linux module and faux device APIs, DMA mask setup, DRM driver/GEM shmem/fbdev/client/atomic/vblank/helpers, and VKMS config/configfs/output APIs declared in listed headers.

## Integration Points
This is the central integration unit for `vkms_config.c`, `vkms_configfs.c`, CRTC/output setup, debugfs, and DRM core registration. It exposes the same create/destroy path to default module creation and configfs-created devices.

## Risks
Failure unwinding must release the devres group and faux device without freeing the config. If configfs registration succeeds but default creation fails, init currently returns the error after destroying the config but does not call unregister in that local branch. Atomic check bounds gamma LUT size, but a questionable expression divides by `sizeof(struct drm_color_lut *)` rather than the struct size, so this check should be reviewed against DRM blob length semantics.

## Test/Build Signals
No build was run. Expected runtime signals are successful module load, optional default `/dev/dri` device creation, configfs availability, and clean module unload.
