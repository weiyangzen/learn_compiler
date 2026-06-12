# Research: sources/linux/drivers/net/dsa/lantiq/mxl-gsw1xx_pce.h

## Purpose
This header contains the PCE parser microcode table for MaxLinear GSW1xx standalone switches. It is a GSW1xx-specific parser program with service-VLAN handling and an IPv6 issue fix noted by the source comments.

## Important APIs/Data Structures
- `INSTR`, `IPV6`, and `LENACCU` encode parser length behavior.
- Output-field enums cover MAC, EtherType, VLAN, service VLAN, IP source/destination, protocol, application, IGMP, and no-output targets.
- Flag enums include standard parser states plus `FLAG_SVLAN`.
- `PCE_MC_M()` packs one row into `struct gswip_pce_microcode`.
- `gsw1xx_pce_microcode[]` is the static table referenced by GSW1xx hardware descriptors.

## Control Flow
This file has no executable control flow. During setup, `mxl-gsw1xx.c` passes this array through `struct gswip_hw_info`, and the common `gswip_pce_load_microcode()` loop writes it into the switch PCE.

## Dependencies
It depends on `lantiq_gswip.h` for the shared microcode entry structure. It is included by `mxl-gsw1xx.c` and consumed by `lantiq_gswip_common.c` at setup time.

## Integration Points
The table integrates the standalone GSW1xx parser with the common GSWIP bridge, VLAN, and FDB logic. It differs from the SoC `lantiq_pce.h` table by including service-VLAN outputs and GSW1xx parser state numbering.

## Risks
Parser microcode is encoded as packed constants with limited self-checking. A bad row can break classification for broad traffic classes such as VLAN, PPPoE, IPv4, or IPv6. The table is specific to GSW1xx descriptors and should not be mixed with SoC GSWIP descriptors.

## Test/Build Signals
Build signals include successful inclusion by `mxl-gsw1xx.c` and correct `ARRAY_SIZE(gsw1xx_pce_microcode)` use. Runtime signals include successful PCE load, working VLAN/SVLAN parsing, valid IPv6 forwarding/classification, and normal bridge/FDB behavior on GSW1xx hardware.
