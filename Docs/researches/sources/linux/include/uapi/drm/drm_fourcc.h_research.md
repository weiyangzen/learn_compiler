# Research: sources/linux/include/uapi/drm/drm_fourcc.h

## Purpose

`drm_fourcc.h` is the authoritative UAPI registry for DRM framebuffer pixel format FourCC values and 64-bit format modifiers. It gives userspace and kernel DRM drivers a common vocabulary for describing scanout, rendering, video, tiled, and compressed buffer layouts. The file is contract-oriented rather than executable: its values are used by KMS framebuffer creation, plane format advertisement, dma-buf sharing, GBM/EGL/Vulkan interop, and driver-private allocation paths.

## Important APIs/Data Structures

- `fourcc_code(a, b, c, d)` packs four ASCII bytes into a little-endian `__u32` format identifier; `DRM_FORMAT_BIG_ENDIAN` can mark big-endian variants.
- `DRM_FORMAT_*` constants cover indexed, darkness, red-only, RG, RGB/BGR, alpha RGB, floating-point RGB, packed YUV, multi-planar YUV, Bayer-like packed layouts, and auxiliary alpha-plane formats.
- `DRM_FORMAT_MOD_VENDOR_*`, `fourcc_mod_code()`, `fourcc_mod_get_vendor()`, and `fourcc_mod_is_vendor()` define the top-byte vendor namespace and low 56-bit payload layout for modifiers.
- Generic modifiers include `DRM_FORMAT_MOD_INVALID`, `DRM_FORMAT_MOD_LINEAR`, and historical `DRM_FORMAT_MOD_NONE`.
- Vendor modifier families include Intel tiling/CCS, Samsung tiles, Qualcomm UBWC/tiled layouts, Vivante tiling/compression extensions, NVIDIA Tegra/block-linear layouts, Broadcom VC4/SAND/UIF, Arm AFBC/AFRC/misc modifiers, Allwinner, Amlogic FBC, MediaTek, Apple GPU tiling, and AMD DCC/tile encodings.
- AMD helper macros `AMD_FMT_MOD_SET()`, `AMD_FMT_MOD_GET()`, and field shift/mask constants encode tile version, tile mode, DCC, XOR, packer, RB, and pipe layout details.

## Control Flow

There is no runtime control flow. The effective flow is a data-description pipeline: userspace chooses a `DRM_FORMAT_*` plus optional `DRM_FORMAT_MOD_*`, passes that pair to DRM ioctls or graphics APIs, and drivers compare exact values against their supported format/modifier sets. Modifier comments define the compatibility rules: the FourCC plus modifier pair must uniquely identify buffer layout, aliases should be avoided, and higher-level consumers should treat modifiers as opaque equality tokens.

## Dependencies

The header includes `drm.h` for DRM UAPI integer types and surrounding userspace ABI conventions. It uses Linux fixed-width aliases such as `__u32` and `__u64`. It is consumed by `drm_mode.h` through `drm_mode_fb_cmd2.pixel_format`, framebuffer modifier arrays, and plane modifier blobs, although this file itself does not include `drm_mode.h`.

## Integration Points

- `DRM_IOCTL_MODE_ADDFB2` and `GETFB2` use `DRM_FORMAT_*` values and per-plane modifier fields to register or inspect framebuffers.
- Plane format lists and `IN_FORMATS` property blobs advertise supported FourCC/modifier combinations to compositors.
- dma-buf import/export paths rely on exact format/modifier agreement across display, render, video, and accelerator drivers.
- Vendor-specific DRM drivers interpret modifier payload bits for hardware allocation, tiling, compression metadata, and auxiliary planes.
- Userspace graphics stacks should intersect advertised format/modifier pairs instead of deriving semantic meaning from vendor payload bits unless they are a driver stack component.

## Risks

- ABI values are permanent; reordering, renumbering, or changing bit meanings would break userspace and cross-driver buffer sharing.
- Aliased modifier definitions can make otherwise compatible buffers fail to interoperate because different drivers expose different tokens for the same layout.
- Modifiers may change plane count, allocation size, or metadata requirements, so assuming FourCC alone determines layout is unsafe.
- Some legacy values such as `DRM_FORMAT_MOD_NONE` have special historical meaning and should not be treated as equivalent to linear in new modifier-aware paths without checking the local ABI expectations.
- Vendor payload macros encode dense bitfields; mistakes in shifts, masks, or canonical format pairings can silently corrupt display or compression metadata interpretation.

## Test/Build Signals

- UAPI header self-consistency is checked by compiling userspace or kernel code that includes `drm_fourcc.h` and uses fixed-width DRM types.
- DRM/KMS tests should verify `ADDFB2`, plane format enumeration, modifier blob parsing, and dma-buf import/export with representative linear, tiled, compressed, single-plane, and multi-plane formats.
- ABI review should confirm newly added modifiers are appended with unique values, documented with canonical FourCC pairings, and approved by affected driver stacks.
- Cross-architecture builds are important because FourCC packing and modifier constants must remain stable across 32-bit and 64-bit userspace.
