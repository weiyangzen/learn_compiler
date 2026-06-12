# Research: sources/linux/drivers/gpu/drm/mgag200/mgag200_vga.c

## Purpose
`mgag200_vga.c` initializes the normal VGA output path for devices that do not need BMC-specific behavior. It creates a DAC encoder, creates a DDC-backed VGA connector, attaches standard DRM helper callbacks, enables connector polling, and attaches the encoder to the connector.

## Important APIs/Data Structures
- Public function: `mgag200_vga_output_init()`.
- Encoder funcs: `mgag200_dac_encoder_funcs` with `drm_encoder_cleanup`.
- Connector helper funcs use `drm_connector_helper_get_modes()` and `drm_connector_helper_detect_from_ddc()`.
- Connector funcs use DRM atomic connector reset/state helpers and `drm_helper_probe_single_connector_modes()`.

## Control Flow
Output init initializes the DAC encoder and sets its possible CRTC mask. It creates the DDC adapter with `mgag200_ddc_create()`, initializes a VGA connector with that DDC bus, adds connector helpers, enables connect/disconnect polling, attaches the connector to the encoder, and returns the first error encountered.

## Dependencies
The file depends on DRM atomic/modeset/probe helpers, the DDC constructor, and `struct mga_device` members for CRTC and output storage. DDC bit assignments must already be populated in `mdev->info`.

## Integration Points
Original G200 pipeline initialization uses `mgag200_vga_output_init()`. The connector participates in atomic KMS through the CRTC and primary plane created by the variant pipeline.

## Risks
- Connector detection depends entirely on DDC; there is no fallback mode list here.
- Failure to create DDC aborts output initialization.
- This path does not perform BMC scanout synchronization and should not be used by variants requiring `sync_bmc`.

## Test/Build Signals
Build signals include DDC and DRM helper APIs resolving. Runtime signals include successful VGA connector creation, EDID mode enumeration, hotplug polling, and encoder attachment.
