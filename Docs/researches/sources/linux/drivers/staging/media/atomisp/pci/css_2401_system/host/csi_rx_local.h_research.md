# Research: sources/linux/drivers/staging/media/atomisp/pci/css_2401_system/host/csi_rx_local.h

## Purpose
Defines local CSI RX frontend/backend state structures used for debug snapshots.

## Important APIs/Data Structures
Defines `csi_rx_fe_ctrl_lane_t`, `csi_rx_fe_ctrl_state_t`, `csi_rx_be_ctrl_state_t`, and `csi_rx_be_ctrl_pec_t`. State includes lane sync/escape/term states, backend enable/status, packet LUTs, compression/custom decode controls, and raw16/raw18 controls.

## Control Flow
No executable flow. It describes the shape filled by private state-get functions.

## Dependencies
Depends on `csi_rx_global.h`.

## Integration Points
Used by `csi_rx_private.h` to read and dump CSI RX frontend/backend register state.

## Risks
State arrays are sized by fixed local constants and global ids; mismatches with hardware register definitions can corrupt dumps or miss fields.

## Test/Build Signals
Build validates state type use. Runtime signal is coherent CSI RX debug output and no assertion failures while dumping receiver state.
