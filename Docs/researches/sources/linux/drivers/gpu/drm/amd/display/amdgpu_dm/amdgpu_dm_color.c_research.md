# Research: sources/linux/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_color.c

## Purpose

`amdgpu_dm_color.c` translates DRM and AMD-specific color-management state into AMD DC stream and plane color-programming objects. It supports legacy CRTC DEGAMMA/CTM/GAMMA properties, optional AMD private plane/CRTC color properties, and the newer DRM plane color pipeline exposed through `drm_colorop`.

The file also documents the AMD hardware color pipeline model and the compromises required when mapping CRTC-level color properties onto pre-blending plane hardware.

## Important APIs and Data Structures

Public entry points are `amdgpu_dm_init_color_mod`, `amdgpu_dm_create_color_properties` under `AMD_PRIVATE_COLOR`, `amdgpu_dm_verify_lut3d_size`, `amdgpu_dm_verify_lut_sizes`, `amdgpu_dm_check_crtc_color_mgmt`, `amdgpu_dm_update_crtc_color_mgmt`, and `amdgpu_dm_update_plane_color_mgmt`.

Blob extraction helpers convert DRM property blobs into typed LUT pointers and sizes: `__extract_blob_lut` for `drm_color_lut` and `__extract_blob_lut32` for `drm_color_lut32`.

Conversion helpers map DRM data to DC structures: `__drm_lut_to_dc_gamma`, `__drm_lut32_to_dc_gamma`, `__drm_ctm_to_dc_matrix`, `__drm_ctm_3x4_to_dc_matrix`, `__drm_3dlut_to_dc_3dlut`, and `__drm_3dlut32_to_dc_3dlut`.

Transfer-function helpers include `amdgpu_tf_to_dc_tf`, `amdgpu_colorop_tf_to_dc_tf`, `__set_input_tf`, `__set_input_tf_32`, `__set_output_tf`, `__set_output_tf_32`, and `__set_legacy_tf`.

Plane programming is split between AMD private properties through `amdgpu_dm_plane_set_color_properties` and DRM colorops through `amdgpu_dm_plane_set_colorop_properties` plus per-colorop helpers for degamma, multiplier, 3x4 matrix, shaper, 3D LUT, and blend stages.

Core data structures come from DRM (`drm_color_lut`, `drm_color_lut32`, `drm_color_ctm`, `drm_color_ctm_3x4`, `drm_colorop_state`) and DC (`dc_transfer_func`, `dc_gamma`, `dc_3dlut`, `tetrahedral_params`, `dc_plane_state`, `dc_stream_state`).

## Control Flow

Color module initialization is minimal: `amdgpu_dm_init_color_mod` calls `setup_x_points_distribution` for the subset of the AMD color module used by DM.

For CRTC color management, `amdgpu_dm_update_crtc_color_mgmt` calls `amdgpu_dm_check_crtc_color_mgmt`. That validator checks LUT sizes, identifies linear/bypass LUTs, handles legacy gamma differences, programs or validates the output transfer function, and records whether CRTC degamma must later be mapped onto a plane degamma block. The update path then maps CRTC CTM into `stream->gamut_remap_matrix` or bypasses it.

For plane color management, `amdgpu_dm_update_plane_color_mgmt` first validates 3D LUT and shaper sizes against hardware capability. It initializes the input transfer function to bypass, attempts plane degamma, rejects simultaneous plane and CRTC degamma use, maps CRTC degamma to the plane when required, maps plane CTM, then tries the DRM colorop path. If the plane has no valid color pipeline or that path returns an error, it falls back to AMD private plane color properties.

The DRM colorop path expects a fixed sequence: degamma 1D curve, multiplier, 3x4 CTM, optionally shaper curve/LUT and 3D LUT when hardware supports 3D LUT, then blend curve/LUT. Each helper finds the matching new colorop state in the atomic state, respects bypass flags, validates type/size where implemented, and writes the corresponding DC plane fields.

The private-property path extracts blobs from `dm_plane_state`, converts LUTs and CTMs, programs shaper and blend transfer functions, and writes the HDR multiplier into `dc_plane_state->hdr_mult`.

## Dependencies

The file includes DRM colorop support, `amdgpu.h`, `amdgpu_mode.h`, `amdgpu_dm.h`, `amdgpu_dm_colorop.h`, `dc.h`, and `modules/color/color_gamma.h`.

It depends on the AMD color module for `mod_color_calculate_degamma_params` and `mod_color_calculate_regamma_params`, on DC fixed-point helpers, on DC color capability structures, and on DRM atomic/color blob helpers.

The AMD private property creation path is compiled only with `AMD_PRIVATE_COLOR`. The colorop path depends on DRM colorop state and the supported transfer-function masks exported by `amdgpu_dm_colorop.c`.

## Integration Points

CRTC initialization in `amdgpu_dm_crtc.c` advertises color-management LUT sizes that this file validates and programs. Plane initialization elsewhere attaches private properties or color pipelines that this file consumes during atomic commits.

`dm_plane_state` and `dm_crtc_state` fields declared in `amdgpu_dm.h` are the bridge from DRM atomic state into DC programming.

`amdgpu_dm_colorop.c` constructs the default color pipeline and publishes supported transfer-function masks used by the colorop update helpers.

The DC commit path relies on this file to prepare `dc_stream_state` and `dc_plane_state` before programming hardware.

## Risks

The mapping between DRM color semantics and DC hardware blocks is not one-to-one. CRTC degamma is mapped to a pre-blending plane block, so simultaneous plane and CRTC degamma is rejected, and multi-plane CRTC color behavior can differ from ideal post-blend semantics.

Legacy gamma handling has documented limitations. Legacy regamma forces an sRGB base and can produce incorrect results for combinations such as inverse color ramps or concurrent atomic degamma.

3D LUT support assumes a 17x17x17 12-bit tetrahedral layout. The code notes that userspace cannot yet select bit depth or stride, so API evolution here can affect conversion logic.

Several helpers return `-EINVAL` for missing colorop stages or unsupported combinations. Because `amdgpu_dm_update_plane_color_mgmt` falls back to private properties when the colorop path fails, a malformed or absent pipeline can be interpreted as using the older property path.

LUT-size validation is critical. Incorrect blob sizes can lead to rejected atomic commits; missing size checks in individual colorop subpaths would risk programming inconsistent DC data.

## Test and Build Signals

Build coverage should include `AMD_PRIVATE_COLOR` enabled and disabled, because property creation and CRTC atomic property callbacks depend on that macro.

Atomic color tests should cover valid and invalid CRTC degamma/gamma sizes, legacy 256-entry gamma, 4096-entry atomic LUTs, linear LUT bypass detection, CTM programming, and simultaneous plane/CRTC degamma rejection.

Plane tests should cover private properties and DRM colorop pipelines with and without hardware 3D LUT capability. Important failure signals are `-EINVAL` for wrong shaper/3D LUT sizes and `-ENOMEM` from color-module allocation/calculation paths.

Visual or CRC-based validation should cover transfer-function mapping for sRGB, PQ, BT.709/BT.2020-style entries, gamma 2.2/2.4/2.6, HDR multiplier behavior, and 3D LUT programming.
