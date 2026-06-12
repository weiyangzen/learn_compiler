# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/atombios_dp.h

## Purpose
`atombios_dp.h` declares legacy AtomBIOS DisplayPort helper functions for AMDGPU. It covers AUX initialization, sink-type detection, DPCD probing, panel-mode detection, link configuration, mode validation, link-training need checks, sink power state, and link training.

## Important APIs/Data Structures
The header declares `amdgpu_atombios_dp_aux_init()`, `amdgpu_atombios_dp_get_sinktype()`, `amdgpu_atombios_dp_get_dpcd()`, `amdgpu_atombios_dp_get_panel_mode()`, `amdgpu_atombios_dp_set_link_config()`, `amdgpu_atombios_dp_mode_valid_helper()`, `amdgpu_atombios_dp_needs_link_train()`, `amdgpu_atombios_dp_set_rx_power_state()`, and `amdgpu_atombios_dp_link_train()`.

## Control Flow
Callers initialize AUX for a connector, read DPCD/sink data, choose panel and link parameters, validate modes against link capacity, power the sink, and run link training during modeset. The implementation performs the firmware command execution and DPCD transactions.

## Dependencies
The declarations require AMDGPU connector types, DRM connector/encoder/display-mode types, and fixed-width integer types in the including context. Implementation depends on DRM DP helpers and AtomBIOS encoder services.

## Integration Points
Legacy DP/eDP connector and encoder code uses this header for DP capability probing and link setup. It connects AMDGPU DDC/AUX state to DRM's `drm_dp_aux` framework.

## Risks
The header exposes functions that assume connector private data and AUX/DDC buses are initialized. Calling them out of order can leave link parameters unset or skip training.

## Test/Build Signals
Build coverage comes from legacy DP display objects. Runtime signals are successful DPCD reads, mode validation matching link capacity, correct sink power transitions, and successful DP/eDP link training.
