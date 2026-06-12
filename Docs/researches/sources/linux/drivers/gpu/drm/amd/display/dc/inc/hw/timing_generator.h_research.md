# Research: sources/linux/drivers/gpu/drm/amd/display/dc/inc/hw/timing_generator.h

## Purpose
`timing_generator.h` defines the generic Output Timing Generator interface and timing-related state. It covers CRTC counters, dynamic refresh, global swap lock, CRC windows, OTG/OPTC register snapshots, blanking, reset triggers, ODM, DSC, DRR, vblank alignment, and PWA controls.

## Important APIs/Data Structures
Key structures include `crtc_position`, `dcp_gsl_params`, `gsl_params`, `drr_params`, `long_vtotal_params`, `vupdate_keepout_params`, `crtc_stereo_flags`, `crc_params`, `dcn_otg_state`, `dcn_optc_reg_state`, and `timing_generator`. Enums describe CRTC state, CRC window selection/poly mode, OTG output mux destination, h-timing dividers, and timing synchronization. `timing_generator_funcs` is the central vtable, with callbacks for timing validation/programming, vertical interrupts, CRTC enable/disable, counter and scanout reads, blanking/color, VGA disable, reset/swap lock, DRR/static screen/test pattern, stereo, double buffering, DWB source, CRC, manual triggers, hardware timing readback, DSC, ODM bypass/combine, GSL, output mux, vblank alignment, update-lock status, OTG/OPTC register state, and PWA enable/disable.

## Control Flow
Mode programming validates and writes timing, configures interrupts and global sync, controls blanking, then enables the CRTC/OTG. Runtime paths query position/frame count, arm vertical interrupts, adjust DRR/vtotal, manage update locks, and read or clear underflow/CRC state.

## Dependencies
It includes `hw_shared.h` and forward-declares `dc_bios`, `dc_crtc_timing`, and DRR-related types. It uses shared test-pattern, DSC, signal, timing, and color structures.

## Integration Points
Concrete OPTC implementations embed this interface. Resource, IRQ, link, and hardware sequence code use it for vblank interrupts, scanout position, mode set, blanking, DSC/ODM setup, and synchronization across pipes.

## Risks
This is a high-fanout contract; adding vtable members requires all ASIC implementations to be updated or guarded. Timing operations are hardware-state sensitive, especially reset triggers, update locks, DRR, and ODM double buffers. Register snapshot structs are large and version-specific.

## Test/Build Signals
Compiler errors expose incomplete vtable initializers. Runtime signals include successful modeset, vblank/vline IRQ operation, scanout position correctness, DRR behavior, CRC validity, ODM split/combine, DSC status, and no OTG underflows.
