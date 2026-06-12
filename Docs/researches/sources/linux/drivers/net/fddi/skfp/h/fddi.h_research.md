# Research: sources/linux/drivers/net/fddi/skfp/h/fddi.h

## Purpose
This header defines basic FDDI wire-level address and MAC frame types plus frame-control and frame-status indicator constants used across the SKFP driver.

## Important APIs/Data Structures
`struct fddi_addr` is the six-byte FDDI address container. `struct fddi_mac` contains destination address, source address, and a large information payload buffer. The header defines `FDDI_MAC_SIZE`, `FDDI_RAW_MTU`, and `FDDI_RAW` for frame sizing.

Frame-control constants include `FC_VOID`, `FC_TOKEN`, `FC_RES_TOKEN`, `FC_SMT_INFO`, `FC_SMT_LAN_LOC`, `FC_SMT_LOC`, `FC_SMT_NSA`, `FC_MAC`, `FC_BEACON`, `FC_CLAIM`, `FC_SYNC_LLC`, `FC_ASYNC_LLC`, `FC_SYNC_BIT`, and `FC_LLC_PRIOR`. Beacon information constants are `BEACON_INFO` and `DBEACON_INFO`. Indicator bits include `C_INDICATOR`, `A_INDICATOR`, `E_INDICATOR`, `I_INDICATOR`, and `L_INDICATOR`.

## Control Flow
The header has no executable flow. Its constants are used when building, classifying, and forwarding frames. For example, `fplustm.c` uses `FC_CLAIM` and `FC_BEACON` to construct special MAC frames, while ESS checks `L_INDICATOR` to detect local RAF frames.

## Dependencies
The header assumes fixed-width SKFP types such as `u_char` are already defined by `types.h`. It is included by core modules through `smc.h` and directly by the assigned C files.

## Integration Points
SMT frame handling uses FDDI addresses for station IDs, SMT headers, and RAF destinations. MAC/FDDI hardware code uses the frame-control constants to program special frames and choose transmit classes. Receive paths use indicator bits to preserve FORMAC frame status information for higher layers.

## Risks
FDDI address byte order is subtle in this driver because hardware/home addresses and canonical addresses are both stored; consumers must know which format they need. `struct fddi_mac` is a generic oversized view, not a precise packed wire header for every frame type. SK-specific local SMT frame controls and indicator bits must not be confused with standard FDDI FC values.

## Test/Build Signals
Compile coverage is broad because most SKFP files include this header. Runtime validation should check claim/beacon frame FC values, SMT frame classification, canonical versus physical address conversion, and propagation of local/implemented indicator bits through receive and ESS RAF handling.
