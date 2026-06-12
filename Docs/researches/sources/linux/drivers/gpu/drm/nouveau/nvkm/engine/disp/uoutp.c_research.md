# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/disp/uoutp.c

## Purpose
Implements the user object for display outputs, covering output acquisition/release, inheritance, detection, EDID retrieval, backlight control, LVDS/HDMI programming, DisplayPort AUX/link training/rates/MST controls, and HDA/ELD audio setup.

## Important APIs and Data Structures
Important methods include `nvkm_uoutp_new`, `nvkm_uoutp_mthd`, `nvkm_uoutp_mthd_acquired`, `nvkm_uoutp_mthd_noacquire`, `nvkm_uoutp_mthd_acquire`, `nvkm_uoutp_mthd_release`, `nvkm_uoutp_mthd_inherit`, `nvkm_uoutp_mthd_detect`, `nvkm_uoutp_mthd_edid_get`, DP helpers for AUX, rates, train, drive, SST, MST ID, and VCPI, plus HDMI, infoframe, LVDS, backlight, and HDA ELD methods. It uses `struct nvkm_outp`, `struct nvkm_ior`, `struct nvkm_head`, output function tables, and `if0012` NVIF argument unions.

## Control Flow
Creation validates ABI version 0, locates the requested output ID, reports output type/protocol metadata, and installs a single user object. Method dispatch separates calls that require an acquired output from calls that are valid without acquisition. DP training copies DPCD, LTTPr, link count, bandwidth, MST, and post-LT adjustment state before invoking the output DP train callback. Audio and infoframe methods validate head ownership, then program DP or HDMI audio paths through the attached IOR function tables. Acquisition and inheritance attach or discover an IOR/head relationship; release tears it down.

## Dependencies
Dependencies are local `outp.h`, `dp.h`, `head.h`, `ior.h`, the I2C subdevice for EDID/AUX paths, and NVIF output ABI definitions. It depends on generation-specific output and IOR callbacks for DP AUX power/xfer, link training, drive settings, HDMI control, LVDS, backlight, HDA, and MST ID allocation.

## Integration Points
The object is exposed by `udisp.c` as `NVIF_CLASS_OUTP`. It is the user-facing control plane for the lower-level SOR/PIOR/DAC implementations, including TU102's DP VCPI callback in `tu102.c`. It also coordinates with connector event routing from `uconn.c` and head lookup from `uhead.c`.

## Risks
The method set has many capability gates; missing callbacks correctly return `-EINVAL`, but userspace must handle partial support across generations. Variable-size ELD/infoframe payloads require careful length validation; ELD is capped at `0x60` bytes. Calls that require an acquired output depend on correct IOR ownership, and MST VCPI programming assumes a valid head and a DP-capable IOR.

## Test and Build Signals
Build signals are successful resolution of all NVIF `if0012` method IDs and output function table fields. Runtime signals are correct EDID/detect results, reliable acquire/release behavior, successful DP AUX transfers and link training, expected HDMI/LVDS/backlight side effects, and no invalid method exposure for unsupported output types.
