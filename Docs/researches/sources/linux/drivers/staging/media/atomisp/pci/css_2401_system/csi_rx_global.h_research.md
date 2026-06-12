# Research: sources/linux/drivers/staging/media/atomisp/pci/css_2401_system/csi_rx_global.h

## Purpose
Declares global CSI receiver limits and extern tables for ISP2401 input-system frontends/backends.

## Important APIs/Data Structures
Defines default counts for short packet LUT entries, long packet LUT entries, frontend data lanes, and backend SID widths. Exposes `N_SHORT_PACKET_LUT_ENTRIES`, `N_LONG_PACKET_LUT_ENTRIES`, `N_CSI_RX_FE_CTRL_DLANES`, and `N_CSI_RX_BE_SID_WIDTH`.

## Control Flow
No executable flow. The C companion provides the constant arrays.

## Dependencies
Depends on `type_support.h` and CSI receiver id types from the broader system headers.

## Integration Points
Used by CSI RX configuration and debug helpers to bound LUT/lane/SID loops per hardware instance.

## Risks
Array dimensions must match `N_CSI_RX_BACKEND_ID` and `N_CSI_RX_FRONTEND_ID`. Incorrect limits cause invalid register access or incomplete configuration.

## Test/Build Signals
Build validates enum dimensions. Runtime signals include correct CSI receiver setup for all ports and no out-of-range assertions in private accessors.
