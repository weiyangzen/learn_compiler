# Research: sources/linux/include/linux/soc/ixp4xx/npe.h

## Purpose
Defines the interface to IXP4xx Network Processing Engines, including register layout, runtime state, message passing, firmware loading, and reference management.

## Important APIs/Data Structures
`struct npe_regs` maps execution, action-point, watchdog, profile, messaging, and FIFO registers. `struct npe` stores ID, validity, register pointer, regmap, and device pointer. APIs include `npe_running()`, message send/receive helpers, `npe_load_firmware()`, `npe_request()`, and `npe_release()`. `npe_name()` indexes `npe_names[]`.

## Control Flow
A client requests an NPE, loads firmware if needed, checks running state, exchanges control messages, and releases the handle when finished.

## Dependencies
Depends on kernel/device types and regmap. The implementation owns firmware format and physical NPE registers.

## Integration Points
IXP4xx Ethernet and packet-processing drivers coordinate with NPE firmware through this API.

## Risks
Message protocol mismatches can hang or desynchronize the NPE. Firmware must be loaded to the correct engine ID.

## Test/Build Signals
Build signals are IXP4xx NPE users compiling. Runtime signals include firmware load success, `npe_running()` true, and control messages completing without timeout.
