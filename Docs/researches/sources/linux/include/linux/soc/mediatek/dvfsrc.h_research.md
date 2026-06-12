# Research: sources/linux/include/linux/soc/mediatek/dvfsrc.h

## Purpose
Declares the MediaTek DVFSRC request/query interface for SoC-wide bandwidth, OPP, and voltage-level coordination.

## Important APIs/Data Structures
`enum mtk_dvfsrc_cmd` defines commands for bandwidth, high-real-time bandwidth, peak bandwidth, OPP, VCORE level, VSCP level, and a max sentinel. `mtk_dvfsrc_send_request()` submits a command/data pair, and `mtk_dvfsrc_query_info()` returns integer state. Disabled builds return `-ENODEV`.

## Control Flow
Consumers send requests to adjust system performance constraints and query DVFSRC-managed state. The implementation handles the hardware or firmware transport.

## Dependencies
Depends on `struct device`, fixed-width types, and `CONFIG_MTK_DVFSRC`.

## Integration Points
Interconnect, power, multimedia, and memory-bandwidth clients can use DVFSRC to coordinate SoC voltage/frequency decisions.

## Risks
Command IDs and units must match the provider. Wrong requests can overconstrain or underconstrain performance. Callers must tolerate `-ENODEV`.

## Test/Build Signals
Build signals include enabled and disabled DVFSRC configurations. Runtime signals include successful supported requests, accurate query responses, and graceful absence handling.
