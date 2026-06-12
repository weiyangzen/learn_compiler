# Research: sources/linux/drivers/gpu/drm/nouveau/nvif/outp.c

## Purpose
Provides client-side NVIF output control for DP, HDMI, LVDS, backlight, OR acquire/release, inheritance, detection, EDID, and infoframe operations.

## Important APIs/data structures
Exports many `nvif_outp_*` functions, including DP MST/SST/AUX/train/rates helpers, HDMI/LVDS setup, backlight get/set, acquire/release for PIOR/SOR/DAC, inheritance helpers, load detect, EDID get, detect, ctor, and dtor. Uses `struct nvif_outp`, protocol/type info, and `struct nvif_outp_*_v0` method payloads.

## Control flow
Most helpers fill versioned method args and call `nvif_mthd()` or `nvif_object_mthd()`. Acquire/inherit update `outp->or` fields on success. Constructor creates `NVIF_CLASS_OUTP`, maps returned type/protocol-specific fields into `outp->info`, and rejects unknown values. EDID allocates a method buffer then duplicates returned EDID bytes for the caller.

## Dependencies
Depends on NVIF display object, output interface class definitions, DP constants, kernel memory allocation, and NVIF logging macros.

## Integration points
Used by Nouveau DRM display code to drive physical encoders/connectors, train DisplayPort links, program HDMI audio/infoframes, and detect sinks.

## Risks
Payload sizes and method versions are hardware/ABI contracts. AUX transfer copies back the original requested size rather than returned size, so callers must manage buffer capacity carefully. Unknown type/protocol causes constructor teardown.

## Test/build signals
Runtime coverage should include DP AUX/train/MST, HDMI enable/infoframes, EDID reads, hotplug detect, backlight controls, and OR acquire/release across DAC/SOR/PIOR outputs.
