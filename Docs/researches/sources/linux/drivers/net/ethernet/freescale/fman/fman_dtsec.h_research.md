# Research: sources/linux/drivers/net/ethernet/freescale/fman/fman_dtsec.h

## Purpose
This header exposes the dTSEC initialization entry point to the rest of the FMan Ethernet stack. It is the narrow public contract for creating and wiring a dTSEC-backed `mac_device`.

## Important APIs/Data Structures
The sole API is `dtsec_initialization(struct mac_device *mac_dev, struct device_node *mac_node, struct fman_mac_params *params)`. It imports `struct fman_mac_params` and MAC exception definitions through `fman_mac.h`, and forward-declares `struct mac_device`.

## Control Flow
The header has no runtime control flow. At compile time it lets the MAC probing code call into `fman_dtsec.c`, which then fills the supplied `mac_device` with dTSEC operation callbacks and private state.

## Dependencies
It depends on `fman_mac.h` for shared MAC types and indirectly on Linux device-tree declarations because the function signature uses `struct device_node`. The actual dTSEC implementation depends on the caller supplying a mapped register base, MAC address, PHY interface, FMan handle, and callback parameters through `mac_device` and `fman_mac_params`.

## Integration Points
This header is consumed by the DPAA MAC-device probe code that chooses a concrete MAC implementation. Its function signature is parallel to `memac_initialization()` in `fman_memac.h`, giving the higher layer a consistent way to initialize different FMan MAC types.

## Risks
The minimal header hides ownership details: callers must know that failure can leave `mac_dev->fman_mac` allocated and then freed internally. Since `struct device_node` is not declared here, successful compilation relies on transitive declarations from included kernel headers or prior includes.

## Test/Build Signals
Build signals are successful inclusion from MAC probe code and type compatibility with `fman_dtsec.c`. Runtime signals are produced by the implementation: successful dTSEC probe, PCS discovery, and installed `mac_device` callbacks.
