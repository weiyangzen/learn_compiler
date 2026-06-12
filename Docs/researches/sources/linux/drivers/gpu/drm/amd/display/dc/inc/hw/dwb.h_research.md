# Research: sources/linux/drivers/gpu/drm/amd/display/dc/inc/hw/dwb.h

## Purpose
`dwb.h` defines the Display Writeback Controller abstraction. It models DWB capabilities, source selection, frame capture, writeback scaling, output CSC/gamma support, stereo/new-content controls, warmup pattern generation, MCIF buffer status, and DWB runtime state.

## Important APIs/data structures
Enums describe software version, DWB source, pipe index, frame-capture enable, scaler coefficient filter type, boundary mode, output CSC mode, OGAM LUT mode, color volume, and color space.

`struct dwb_efc_hdr_metadata` and `struct dwb_efc_display_settings` hold HDR/color metadata used by EFC-related writeback paths. `struct dwb_warmup_params` configures pattern-generator warmup. `struct dwb_caps` reports hardware version, software version, adapter ID, pipe count, and capability bits for DWB, OGAM, WBSCL, OCSC, stereo, and 4K120.

`struct dwbc` stores the function table, context, instance, MCIF pointer, enable/status fields, input source, output black flag, transfer function, output color space, EFC/DRC flags, source plane instance, mask, OTG instance, MVC config, and current DWB parameters.

`struct dwbc_funcs` exposes caps, enable/disable/update/status, frame-capture enable, scaler programming, stereo, new-content notification, warmup, MCIF buffer line query, optional FP output CSC/OGAM, input transfer function, DRR timestamp, and DWB status.

## Control flow
Writeback setup selects a source, configures scaler/color/MCIF buffers, enables the DWBC, updates parameters as needed, and disables it on teardown. MCIF buffer queries support capture progress and overrun detection.

## Dependencies
The header includes `dal_types.h` and `dc_hw_types.h` and forward-declares `mcif_wb`.

## Integration points
`resource_pool` owns DWBC and MCIF writeback blocks; `pipe_ctx` can reference them. HWSS block-sequence operations include DWB enable/disable/update and MPC DWB mux configuration.

## Risks
Writeback crosses display, memory, scaler, and color paths. Incorrect source selection or MCIF programming can capture wrong content or overrun buffers. Optional FP-gated functions must be guarded by configuration.

## Test/build signals
Build signals include DWBC implementations and conditional FP compilation. Runtime signals include successful capture, correct output scaling/color, MCIF overrun absence, frame-capture toggling, stereo behavior, and clean enable/update/disable transitions.
