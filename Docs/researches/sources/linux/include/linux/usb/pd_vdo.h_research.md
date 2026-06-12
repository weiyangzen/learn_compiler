# Research: sources/linux/include/linux/usb/pd_vdo.h

## Purpose
Defines USB PD Vendor Defined Message Object (VDO) constructors, parsers, identity objects, cable/AMA/VPD objects, SVID helpers, alternate-mode SIDs, and VDM timing constants.

## Important APIs/Data Structures
`VDO` builds VDM headers; `PD_VDO_*` helpers extract VID, structured flag, version, object position, command, and command type. Identity helpers cover ID Header, Cert Stat, Product, UFP, DFP, passive cable, active cable VDO1/VDO2, AMA, VPD, and SVID objects. Constants describe product types, connector types, USB speeds, cable current/voltage/latency, active-cable properties, ChromeOS UVDM commands, USB-IF SIDs, and VDM timers.

## Control Flow
PD policy code sends Discover Identity/SVIDs/Modes and Enter/Exit Mode messages, then parses returned VDO arrays by index. Cable and partner identity fields drive Type-C capabilities, VCONN policy, USB speed selection, and alternate-mode entry.

## Dependencies
Includes `pd.h` and bitfield helpers. It is consumed by TCPM, Type-C alternate-mode, cable, partner, and platform policy code.

## Integration Points
Integrates PD VDM negotiation with DisplayPort/MHL/USB4/ChromeOS vendor commands, Type-C partner identity, cable capability discovery, and mux/orientation policy.

## Risks
Many field definitions vary by PD revision and SOP target; using a PD2 cable macro for PD3 identity can misparse objects. VDO array indexes overlap by product type, so policy must branch before indexing. Cable speed/current/VCONN fields influence safety and link mode decisions.

## Test/Build Signals
Signals include VDM header encode/decode checks, Discover Identity parsing for UFP/DFP/passive/active/VPD cases, SVID list parsing, alternate-mode command timing, and cable capability decisions for USB2/USB3/USB4.
