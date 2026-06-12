# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_phy.h

## Purpose
`link_dp_phy.h` declares the DP PHY control interface for enabling/disabling link output, programming lane drive settings, controlling FEC state, and writing receiver power control.

## Important APIs/Data Structures
The exported functions are `dp_enable_link_phy`, `dp_disable_link_phy`, `dp_set_hw_lane_settings`, `dp_set_drive_settings`, `dp_set_fec_ready`, `dp_set_fec_enable`, and `dpcd_write_rx_power_ctrl`. They operate on `struct dc_link`, `struct link_resource`, `struct dc_link_settings`, and `struct link_training_settings`.

## Control Flow
The header has no executable flow. It separates low-level PHY output state, training lane drive programming, and FEC sequencing so training and capability verification code can call them in a stable order.

## Dependencies
It includes `link_service.h` for link, resource, signal, clock, and training-setting types. Implementation details such as HWSS and encoder callbacks remain hidden in the C file.

## Integration Points
This interface is consumed by DP training, DP capability verification, and link power-management paths. It is the narrow boundary between protocol decisions and hardware output programming.

## Risks
Callers must sequence these APIs correctly: FEC ready is intended before training, FEC enable after training, and receiver power state must not conflict with synchronous training. The header cannot enforce valid link resources or encoder assignment.

## Test/Build Signals
Compile-time checks validate signatures. Runtime signals include successful link output transitions, lane-setting propagation during training, and FEC state updates on capable links.
