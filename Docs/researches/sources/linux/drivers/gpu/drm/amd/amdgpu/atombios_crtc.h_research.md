# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/atombios_crtc.h

## Purpose
`atombios_crtc.h` declares legacy AtomBIOS CRTC and PLL helper functions used by AMDGPU display modesetting code. It provides prototypes for overscan/scaler setup, CRTC enable/blank/lock/powergate operations, timing programming, display-clock programming, and pixel PLL preparation/programming.

## Important APIs/Data Structures
The header exposes functions such as `amdgpu_atombios_crtc_overscan_setup()`, `amdgpu_atombios_crtc_scaler_setup()`, `amdgpu_atombios_crtc_set_dtd_timing()`, `amdgpu_atombios_crtc_set_disp_eng_pll()`, `amdgpu_atombios_crtc_set_dce_clock()`, `amdgpu_atombios_crtc_program_pll()`, `amdgpu_atombios_crtc_prepare_pll()`, and `amdgpu_atombios_crtc_set_pll()`. It references DRM CRTC/display mode objects, AMDGPU device state, and spread-spectrum data.

## Control Flow
The header itself only declares calls. Runtime flow in the implementation builds AtomBIOS parameter blocks from DRM modes and AMDGPU encoder/connector state, then executes Atom command tables through `amdgpu_atom_execute_table()`.

## Dependencies
The prototypes require DRM display types, `struct amdgpu_device`, `struct amdgpu_atom_ss`, fixed-width integer types, and boolean support from existing AMDGPU display include context.

## Integration Points
Legacy DCE modesetting code uses these helpers when enabling CRTCs, programming scaler/overscan/timings, preparing display PLLs, and setting pixel clocks. The helpers integrate with AtomBIOS command tables and the generic AMDGPU PLL computation code.

## Risks
The header is a narrow declaration layer, but callers must supply valid DRM/AMDGPU objects and mode data. Incorrect prototype usage can lead to wrong AtomBIOS command arguments or PLL settings in the implementation.

## Test/Build Signals
Build coverage comes from display modesetting objects including this header. Runtime signals are successful legacy display modesets, correct PLL clock selection, and stable blank/enable/powergate transitions.
