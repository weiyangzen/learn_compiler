# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/macsec/MSS_Egress_registers.h

## Purpose
This header defines egress MACsec Security System register addresses and C bitfield views for egress control and LUT access registers. It supports the MACsec API implementation that programs egress CTL, classifier, SC/SA, key, status, and counter tables through MDIO.

## Important APIs/Data Structures
Register constants include `MSS_EGRESS_CTL_REGISTER_ADDR`, egress SA expired and threshold-expired status addresses, and egress LUT address/control/data register addresses. Structures are `mss_egress_ctl_register`, `mss_egress_lut_addr_ctl_register`, and `mss_egress_lut_ctl_register`, each exposing 16-bit register words with named bitfields.

## Control Flow
There is no executable flow. `macsec_api.c` fills the LUT select/address fields, sets read or write bits, and toggles the egress counter clear bit through these layouts.

## Dependencies
The header relies on standard C bitfields and unsigned short word overlays. It is included by `macsec_api.c`, which supplies MDIO access and serialization.

## Integration Points
These definitions are the hardware register contract for egress MACsec table operations. They connect the high-level `aq_mss_*_egress_*` APIs to vendor MMD register addresses.

## Risks
Bitfield ordering and register-pair sequencing are critical. If compiler layout or hardware documentation assumptions diverge, control writes can set wrong egress behavior. The `external_classification_enable` comment indicates a bit that should remain zero; accidental writes could select unsupported classification behavior.

## Test/Build Signals
Build confirms consumers can instantiate and access the register overlays. Runtime signals include successful egress table writes/reads, counter clearing, and correct SA expired status access through MACsec API calls.
