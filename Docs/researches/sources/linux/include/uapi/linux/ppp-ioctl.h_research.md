# Research: sources/linux/include/uapi/linux/ppp-ioctl.h

## Purpose
Defines the ioctl ABI for configuring PPP units, channels, compression, filters, network-protocol modes, idle statistics, and L2TP PPP stats.

## Important APIs/Data Structures
Key structures are `struct npioctl`, `struct ppp_option_data`, and `struct pppol2tp_ioc_stats`; ioctl commands include `PPPIOCGFLAGS`, `PPPIOCSFLAGS`, async-map and MRU controls, compression setup, BPF pass/active filters, unit/channel attach/connect operations, idle queries, and bridge/unbridge commands.

Source inventory: 0 struct declarations, 0 named or anonymous enum declarations, 0 macro definitions, and 34 ioctl-style command encodings. Representative structs: `npioctl`, `ppp_option_data`, `pppol2tp_ioc_stats`. Representative enums: none found in this header. Representative macros: `_PPP_IOCTL_H`, `SC_COMP_PROT`, `SC_COMP_AC`, `SC_COMP_TCP`, `SC_NO_TCP_CCID`, `SC_REJ_COMP_AC`, `SC_REJ_COMP_TCP`, `SC_CCP_OPEN`, `SC_CCP_UP`, `SC_ENABLE_IP`, `SC_LOOP_TRAFFIC`, `SC_MULTILINK`, `SC_MP_SHORTSEQ`, `SC_COMP_RUN`, `SC_DECOMP_RUN`, `SC_MP_XSHORTSEQ`.

## Control Flow
PPP daemons open PPP control or channel devices, issue ioctls to create or attach units, set link options and filters, bind network protocol modes, then query stats or disconnect channels during teardown.

## Dependencies
Includes `linux/compiler.h`, `linux/ppp_defs.h`, `linux/filter.h`, and `linux/ioctl.h`. Direct includes: `linux/types.h`, `linux/compiler.h`, `linux/ppp_defs.h`. Include guard: `_PPP_IOCTL_H`. Representative ioctl commands: `PPPIOCGFLAGS`, `PPPIOCSFLAGS`, `PPPIOCGASYNCMAP`, `PPPIOCSASYNCMAP`, `PPPIOCGUNIT`, `PPPIOCGRASYNCMAP`, `PPPIOCSRASYNCMAP`, `PPPIOCGMRU`, `PPPIOCSMRU`, `PPPIOCSMAXCID`, `PPPIOCGXASYNCMAP`, `PPPIOCSXASYNCMAP`, `PPPIOCXFERUNIT`, `PPPIOCSCOMPRESS`, `PPPIOCGNPMODE`, `PPPIOCSNPMODE`.

## Integration Points
Used by pppd, PPP generic driver, PPP over L2TP, BPF socket filters, and network device creation paths for PPP links.

## Risks
Ioctl numbers and payload layouts are long-lived ABI. There are 32-bit and 64-bit idle structures sharing command numbers, so compat handling and time-size assumptions are sensitive.

## Test/Build Signals
Signals include pppd compile compatibility, PPP unit/channel ioctl tests, compat tests for idle stats, BPF filter option tests, and L2TP PPP stats queries.
