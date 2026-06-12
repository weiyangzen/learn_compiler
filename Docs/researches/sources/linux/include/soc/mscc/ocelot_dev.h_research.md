# Research: sources/linux/include/soc/mscc/ocelot_dev.h

## Purpose
This header defines the register field contract for an Ocelot per-port DEV block. It covers port and PHY resets, MAC enable and mode bits, VLAN tag awareness, inter-frame gap and half-duplex parameters, sticky MAC error/status bits, MAC merge/preemption controls, PCS1G/PCS2G5 settings, in-band status, auto-negotiation, and signal-detect behavior.

## Important APIs/Data Structures
The file exposes only preprocessor macros. Important groups include `DEV_CLOCK_CFG_*` for reset and link speed, `DEV_MAC_*` for MAC configuration and sticky status, `DEV_MM_*` for MAC merge verification/status, `DEV_PCS1G_*` and `DEV_PCS2G5_*` for PCS configuration, and field helpers following the Ocelot pattern of value macro, `_M` mask, and `_X()` extractor.

## Control Flow
There is no C control flow. Driver control flow is implied by register programming sequences: reset port/MAC/PCS, configure link mode and IFG, enable RX/TX, configure PCS or in-band negotiation, and read sticky/status bits for diagnostics.

## Dependencies
The header depends on `BIT()` and `GENMASK()` from Linux bit helpers being visible through the including translation unit. It has a standalone include guard and no direct includes.

## Integration Points
It is used by Ocelot switch port setup paths, phylink/mac_config style code, PCS handling, Energy Efficient Ethernet setup, frame preemption support, and per-port diagnostics. It complements `ocelot_sys.h`, `ocelot_qsys.h`, and `ocelot_hsio.h` because link bring-up spans MAC, queueing, system counters, and SERDES/PCS state.

## Risks
The macros are close to hardware and provide no validation of link speed encodings, timer units, or legal combinations. Ordering matters for reset, PCS, MAC enable, and sticky-bit clearing but is not represented in this header.

## Test/Build Signals
Compile signals come from Ocelot Ethernet drivers including the header. Runtime signals include link-up across speeds, PCS auto-negotiation, EEE behavior, frame preemption verification, MAC error counters/sticky bits, and packet TX/RX through each port.
