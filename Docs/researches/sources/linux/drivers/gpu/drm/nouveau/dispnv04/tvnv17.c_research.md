# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv04/tvnv17.c

## Purpose
This file implements NV17/NV4x internal TV encoder support. It handles load detection, mode enumeration/validation, DPMS, prepare/commit, mode programming for low-definition and component TV modes, save/restore, connector properties, and DRM encoder creation.

## Important APIs/Data Structures
- `nv42_tv_sample_load()` and `nv17_tv_detect()` detect attached TV loads and classify composite, S-Video, component, or SCART subconnectors.
- `nv17_tv_get_modes()`, `nv17_tv_mode_valid()`, and `nv17_tv_mode_fixup()` expose norm-dependent mode behavior.
- `nv17_tv_dpms()`, `nv17_tv_prepare()`, `nv17_tv_mode_set()`, and `nv17_tv_commit()` perform hardware programming.
- `nv17_tv_create_resources()` and `nv17_tv_set_property()` attach and update legacy TV properties.
- `nv17_tv_create()` allocates `struct nv17_tv_encoder` and attaches it to a connector.

## Control Flow
Creation initializes default properties and registers the encoder. Detection samples DAC load pins, applies board quirks when present, and updates the connector subconnector property. Mode enumeration chooses low-definition mode tables or generated HD/component modes based on the selected norm. Prepare disables conflicting FP output, routes DACCLK, and sets CRTC bits. Mode set fills the legacy mode register cache and either programs PTV/TV encoder state or component TV registers. Commit applies rescaler/properties, loads the TV state, programs test control, and powers the output on.

## Dependencies
The file depends on DRM CRTC/probe helpers, nouveau device/register/encoder/connector/CRTC helpers, GPIO helpers, and the tables and state helpers from `tvnv17.h` and `tvmodesnv17.c`.

## Integration Points
It plugs into DRM encoder helper callbacks and nouveau's I2C-like encoder function table for mode/resource/property operations. It coordinates with RAMDAC, flat-panel routing, GPIO TVDAC controls, DCB TV configuration, and connector property management.

## Risks
Load detection is hardware-sensitive and has chipset-specific handling for NV42/NV43. Property changes can trigger full reprobes or CRTC mode resets, so they must not occur while inappropriate DPMS states are active. The component CTV register programming is partly undocumented and can conflict with flat-panel resources.

## Test/Build Signals
Useful signals include correct subconnector detection from pin masks, valid mode lists for each `tv_norm`, rejected invalid interlace/doublescan combinations, live overscan/flicker/saturation/hue updates, and successful suspend/resume restoration of DACCLK and TV state.
