# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/hw_atl2/hw_atl2_llh.h

## Purpose
This header declares the ATL2 low-level hardware access API. It gives implementation files a stable set of function names for programming ATL2-specific registers without exposing the generated register address catalog directly.

## Important APIs/Data Structures
The header forward-declares `struct aq_hw_s` and declares helpers for RPF/RSS selection, new RPF enable, L2 and VLAN filter tags, TX queue random mapping, TX buffer clock gating, TX scheduler arbitration and credits, hardware version, launch-time setup, action resolver records, shared-buffer access, host-finished/MCP-finished bits, boot register access, and host request interrupt clearing.

## Control Flow
The header has no executable flow. Its function grouping reflects the expected configuration flow: RPF/RSS setup, TX scheduler setup, action resolver programming, and firmware MIF shared-buffer/boot handshakes.

## Dependencies
It includes `<linux/types.h>` for `u8` and `u32`. The corresponding implementation depends on `hw_atl2_llh_internal.h` and `aq_hw_utils.h`.

## Integration Points
The header is included by ATL2 hardware initialization and firmware utility code. It separates callers from raw register constants while allowing direct, synchronous hardware programming in performance-sensitive paths.

## Risks
The API is low level and does not return errors for most writes. Callers must explicitly check aggregate hardware error flags through the broader Aquantia helpers. MIF shared-buffer helpers expose raw dword offsets, so incorrect caller-side struct offset calculations can corrupt firmware input or read unrelated output.

## Test/Build Signals
Successful compilation checks that all declared helpers are implemented. Runtime signals are indirect: ATL2 boot completion, firmware command acknowledgments, packet filtering behavior, RSS steering, and scheduler settings must all work through this API.
