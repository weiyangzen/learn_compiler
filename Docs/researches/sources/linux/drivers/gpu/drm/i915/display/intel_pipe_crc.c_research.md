# Research: sources/linux/drivers/gpu/drm/i915/display/intel_pipe_crc.c

## Purpose
This file implements pipe CRC debugfs/DRM CRTC CRC source handling for Intel display hardware. It validates source names, maps them to platform-specific CRC control register values, toggles hardware workarounds, and enables/disables CRC capture around pipe state.

## Important APIs/Data Structures
Public APIs are `intel_crtc_crc_init()`, `intel_crtc_get_crc_sources()`, `intel_crtc_verify_crc_source()`, `intel_crtc_set_crc_source()`, `intel_crtc_enable_pipe_crc()`, and `intel_crtc_disable_pipe_crc()`. It uses `struct intel_pipe_crc` in each CRTC, `enum intel_pipe_crc_source`, `struct intel_crtc`, and `struct intel_display`.

## Control Flow
Source strings are parsed against `pipe_crc_sources`. Validity and control-register encoding dispatch by display generation/platform: i8xx, i9xx, VLV/CHV, ILK/SNB, IVB/HSW, and SKL+. Setting a source requires the pipe power domain to be enabled, optionally commits an internal atomic state to toggle CRC-related workarounds, writes `PIPE_CRC_CTL`, resets skipped counts, and undoes VLV scramble reset when disabling. Enable/disable helpers reprogram or clear the register during pipe transitions, with IRQ synchronization on disable.

## Dependencies
The file depends on debugfs/CRC plumbing, Intel atomic commits, display IRQ workarounds, MMIO helpers, pipe CRC register macros, parent IRQ synchronization, encoder enumeration for `auto` source selection, and platform flags.

## Integration Points
It backs DRM CRTC CRC APIs used by debugfs and display tests. Atomic workaround toggles interact with PSR, Haswell eDP transcoder behavior, and old mobile C-state IRQ workarounds.

## Risks
Wrong CRC source selection can produce invalid or unstable CRCs, especially around DP/TV tap points and VLV symbol scrambling. Internal atomic commits can deadlock unless `-EDEADLK` retry is handled correctly. Disabling must swallow pending CRC IRQs until hardware stops generating them.

## Test/Build Signals
Requires `CONFIG_DEBUG_FS` for active APIs. Runtime signals include unknown/invalid source debug logs, pipe-off `-EIO`, workaround toggle WARNs, and stable CRC values in IGT-style pipe CRC tests across source names and platforms.
