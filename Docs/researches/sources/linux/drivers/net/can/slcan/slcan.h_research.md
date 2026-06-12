# Research: sources/linux/drivers/net/can/slcan/slcan.h

## Purpose
This header declares the small interface between slcan's core line-discipline implementation and its ethtool support file.

## Important APIs/data structures
It declares `slcan_err_rst_on_open()`, `slcan_enable_err_rst_on_open()`, and external `slcan_ethtool_ops`. The actual `struct slcan` is intentionally private to `slcan-core.c`.

## Control flow
The header has no executable flow. It allows `slcan-ethtool.c` to query and update core command flags through netdevice pointers, and allows `slcan-core.c` to assign the ethtool operations table.

## Dependencies
It assumes users include suitable netdevice and ethtool declarations before or through their own includes. Both consumers are part of the same `slcan.o` object defined by the local Makefile.

## Integration points
This is the only local cross-file contract in the slcan subdirectory. It keeps ethtool functionality split out without exposing the full line-discipline state structure.

## Risks
The prototypes accept `struct net_device *`; incorrect callers could pass non-slcan devices, but the functions are local to the linked slcan object and are only used by slcan's ethtool operations. Expanding this header should preserve the private nature of `struct slcan` unless broader sharing is required.

## Test/build signals
Successful compilation of both slcan objects verifies declarations match definitions. Runtime tests of the ethtool private flag exercise both functions declared here.
