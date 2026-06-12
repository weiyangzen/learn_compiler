# Research: sources/linux/include/linux/i3c/ccc.h

## Purpose
This header defines I3C Common Command Code constants and payload structures. CCCs are standardized broadcast or directed commands used for dynamic address assignment, event enablement, maximum transfer lengths, device identity, bus status, master handoff, bridged targets, HDR capability, and extended timing.

## Important APIs/Data Structures
Macros build CCC IDs with `I3C_CCC_ID()` and classify broadcast versus direct commands. Command constants cover ENEC, DISEC, ENTAS, RSTDAA, SETMWL, SETMRL, ENTDAA, DEFSLVS, SETDASA, SETNEWDA, GETPID, GETBCR, GETDCR, GETSTATUS, GETMXDS, GETHDRCAP, SETXTIME, GETXTIME, and vendor CCCs. Payload structs include event masks, max write/read lengths, DEFSLVS descriptors, test mode, address assignment, PID/BCR/DCR/status reads, master handoff, bridged slave targets, max data speed, HDR capability, XTIME set/get, and generic `struct i3c_ccc_cmd`.

## Control Flow
Master-controller code builds an `i3c_ccc_cmd` with one or more destinations and DMA-able payload buffers. Broadcast commands should have one destination, while directed read commands set `rnw` and collect data from a target. Device enumeration and capability discovery use sequences of these CCC payloads to assign addresses and fill `struct i3c_device_info`.

## Dependencies
The header depends on `linux/bitops.h` and `linux/i3c/device.h` for I3C error codes and related device definitions. Many payload fields use packed layout and explicit endian types.

## Integration Points
It integrates with I3C master controller drivers, I3C core enumeration, in-band interrupt control, HDR mode setup, multi-master support, bridge support, and device capability discovery.

## Risks
CCC payloads are wire-format data; packing, endian conversion, and DMA-safe buffers matter. Broadcast/direct ID construction must match the command type. Some fields are valid only when related BCR capability bits are set. Variable-length payloads require exact allocation sizing.

## Test/Build Signals
Build I3C core and master drivers. Runtime signals include ENTDAA address assignment, GETPID/BCR/DCR capability reads, ENEC/DISEC event changes, SET/GET max lengths, HDR capability discovery, XTIME command handling, and error-code propagation through `i3c_ccc_cmd.err`.
