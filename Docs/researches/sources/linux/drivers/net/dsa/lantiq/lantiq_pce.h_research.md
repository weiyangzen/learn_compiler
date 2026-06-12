# Research: sources/linux/drivers/net/dsa/lantiq/lantiq_pce.h

## Purpose
This header contains the parser and classification engine microcode used by the Lantiq/Intel SoC GSWIP driver. The common setup path loads this table into hardware so the switch can parse Ethernet, VLAN, PPPoE, IPv4, IPv6, transport, and IGMP fields.

## Important APIs/Data Structures
- Output-field enums such as `OUT_MAC0`, `OUT_ETHTYP`, `OUT_VTAG0`, `OUT_IP0`, `OUT_SIP0`, `OUT_DIP0`, and `OUT_PROT` describe parser extraction targets.
- Length-type macros `INSTR`, `IPV6`, and `LENACCU` encode parser length behavior.
- Flag enums such as `FLAG_VLAN`, `FLAG_PPPOE`, `FLAG_IPV4`, `FLAG_IPV6`, `FLAG_IGMP`, and `FLAG_END` encode parser state.
- `MC_ENTRY()` packs value, mask, next-state, output field, length, type, flags, and IPv4 length into `struct gswip_pce_microcode`.
- `gswip_pce_microcode[]` is the static table consumed by SoC hardware descriptors.

## Control Flow
This file has no executable control flow. At runtime, `lantiq_gswip.c` points `struct gswip_hw_info.pce_microcode` at `gswip_pce_microcode`, and `gswip_pce_load_microcode()` in the common code writes each entry into the PCE table.

## Dependencies
It depends on `lantiq_gswip.h` for `struct gswip_pce_microcode`. The table is included by `lantiq_gswip.c` and loaded by the common GSWIP setup code.

## Integration Points
The array integrates with `gswip_xrx200` and `gswip_xrx300` hardware descriptors. Its contents define what packet fields the PCE can classify for later bridge, VLAN, FDB, and exception handling.

## Risks
Microcode entries are opaque packed constants; mistakes are hard to diagnose and can break packet parsing globally. The table is hardware-specific, so it should not be reused blindly for GSW1xx devices, which have a separate PCE table with service-VLAN and IPv6 fixes.

## Test/Build Signals
Build signals are inclusion by the SoC GSWIP driver and correct array sizing through `ARRAY_SIZE(gswip_pce_microcode)`. Runtime signals include successful PCE microcode load, valid VLAN/IPv4/IPv6/IGMP classification, and absence of parser-related forwarding regressions.
