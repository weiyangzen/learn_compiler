# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/macsec/MSS_Ingress_registers.h

## Purpose
This header defines ingress MACsec Security System register addresses and bitfield views for ingress control and LUT access. It supports programming ingress pre-control, pre-class, SC/SA, key, post-class, post-control, and MIB tables.

## Important APIs/Data Structures
Register constants include `MSS_INGRESS_CTL_REGISTER_ADDR`, `MSS_INGRESS_LUT_ADDR_CTL_REGISTER_ADDR`, `MSS_INGRESS_LUT_CTL_REGISTER_ADDR`, and `MSS_INGRESS_LUT_DATA_CTL_REGISTER_ADDR`. Structures are `mss_ingress_ctl_register`, `mss_ingress_lut_addr_ctl_register`, and `mss_ingress_lut_ctl_register`. The LUT select bitfield enumerates ingress table IDs 0 through 6.

## Control Flow
There is no runtime flow in this header. `macsec_api.c` uses the LUT address and operation overlays to select a table row, trigger a read or write, and then access data words through the ingress LUT data window.

## Dependencies
The header depends on C bitfield layout and 16-bit word overlays. MDIO semantics, locking, and error handling are supplied by `macsec_api.c`.

## Integration Points
It is included only by the MACsec API implementation. The structures bridge public `aq_mss_get/set_ingress_*` record APIs to the vendor MMD register interface.

## Risks
Incorrect LUT select values or bit positions can program the wrong ingress table. The ingress control bits include policy-sensitive behavior such as `drop_kay_packet`, `check_icv`, `remove_sectag`, and `global_validate_frames`; callers that write these words must preserve unrelated fields.

## Test/Build Signals
Build validates structure field names used by the implementation. Runtime signals include successful ingress table round trips, counter clearing through `clear_count`, and expected packet validation/drop behavior when MACsec is configured.
