# Research: sources/linux/include/uapi/linux/ppp_defs.h

## Purpose
Defines protocol constants and statistics structures shared by PPP userspace and kernel code.

## Important APIs/Data Structures
Exports frame constants, protocol numbers, FCS constants, `enum NPmode`, and statistics structures including `pppstat`, `vjstat`, `compstat`, `ppp_stats`, `ppp_comp_stats`, and idle-time variants `ppp_idle`, `ppp_idle32`, and `ppp_idle64`.

Source inventory: 0 struct declarations, 0 named or anonymous enum declarations, 0 macro definitions, and 0 ioctl-style command encodings. Representative structs: `pppstat`, `vjstat`, `compstat`, `ppp_stats`, `ppp_comp_stats`, `ppp_idle`, `ppp_idle32`, `ppp_idle64`. Representative enums: `NPmode`. Representative macros: `_UAPI_PPP_DEFS_H_`, `PPP_HDRLEN`, `PPP_FCSLEN`, `PPP_MRU`, `PPP_ADDRESS`, `PPP_CONTROL`, `PPP_PROTOCOL`, `PPP_ALLSTATIONS`, `PPP_UI`, `PPP_FLAG`, `PPP_ESCAPE`, `PPP_TRANS`, `PPP_IP`, `PPP_AT`, `PPP_IPX`, `PPP_VJC_COMP`.

## Control Flow
PPP code uses protocol constants to classify frames and network protocols, tracks statistics in the exported structs, and passes idle/stat data through ioctls from `ppp-ioctl.h`.

## Dependencies
Uses fixed-width integer types through included UAPI environment and standard C scalar layout. Direct includes: `linux/types.h`. Include guard: `_UAPI_PPP_DEFS_H_`.

## Integration Points
Shared by PPP generic driver, pppd, compression modules, VJ compression code, and PPP-over-* transports.

## Risks
Protocol constants are wire-visible and stats layouts are ioctl-visible. The multiple idle structures exist to handle time width compatibility, so changing them can break 32-bit userspace.

## Test/Build Signals
Signals include PPP compile coverage, ioctl stats round trips, pppd compatibility, and packet framing/FCS tests.
