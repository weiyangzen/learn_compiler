# Research: sources/linux/include/linux/usb/pd.h

## Purpose
Defines USB Power Delivery protocol constants, message layouts, PDO/RDO constructors and parsers, timers, and optional Type-C power-delivery class registration APIs.

## Important APIs/Data Structures
Enums define control, data, and extended PD message types. `PD_HEADER`, `PD_EXT_HDR`, and accessors build and parse message headers. `struct pd_message` and `struct pd_chunked_ext_message_data` describe on-wire messages. `struct sink_caps_ext_msg` models the Sink Capabilities Extended block. PDO/RDO macros encode fixed, battery, variable, PPS APDO, SPR/EPR AVS APDO, fixed/battery/PPS/AVS requests, and Enter_USB data. Type-C integration structs describe registered PD instances and capabilities.

## Control Flow
TCPM/TCPCI and Type-C policy code constructs PD headers and payload objects, transmits `struct pd_message`, parses received headers/PDOs/RDOs, applies timers/counters, and optionally registers capabilities with the Type-C class when `CONFIG_TYPEC` is enabled.

## Dependencies
Depends on bitfield helpers, kernel types, endian helpers, and `linux/usb/typec.h`. Type-C registration APIs are compiled only when `CONFIG_TYPEC` is enabled.

## Integration Points
Used by TCPM, TCPCI, Type-C partner/cable/power-delivery class code, charger/power-supply policy, and USB4/Enter_USB negotiation.

## Risks
The macros encode wire-level units; wrong units or field masks produce invalid power contracts. Extended messages require chunk-size accounting. The inline `pdo_epr_avs_apdo_max_voltage_mv` reads the min-voltage field in this header, so consumers should verify behavior against expected PD spec fields. Endian-specific helpers must be used for on-wire headers.

## Test/Build Signals
Signals include PD message encode/decode tests, PDO/RDO unit conversion checks, PD2/PD3 revision handling, extended chunk count validation, Type-C class registration when enabled, and negotiation traces for fixed, PPS, SPR AVS, and EPR AVS supplies.
