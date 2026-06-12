# Research: sources/linux/drivers/net/ethernet/freescale/fman/fman_tgec.h

## Purpose
Declares the 10G FMan MAC initialization entry point used by the generic FMan MAC platform driver.

## Important APIs/data structures
The single API is `tgec_initialization(struct mac_device *mac_dev, struct device_node *mac_node, struct fman_mac_params *params)`. It forward-declares `struct mac_device` and includes `fman_mac.h` for parameter and exception definitions.

## Control flow
There is no executable logic. `mac.c` retrieves this function through the device-tree match table and calls it during MAC probe for `fsl,fman-xgec`.

## Dependencies
Depends on FMan MAC definitions and device tree types. The concrete implementation is in `fman_tgec.c`.

## Integration points
This header links the generic MAC probe layer to the TGEC backend without exposing TGEC register details.

## Risks
The header is intentionally narrow; any backend feature needed by callers must be exposed through `struct mac_device` callbacks, not by adding direct TGEC APIs.

## Test/build signals
Compile-time signal is successful inclusion by `mac.c` and `fman_tgec.c`. Runtime signal is `mac.c` invoking TGEC initialization for the XGEC compatible string.
