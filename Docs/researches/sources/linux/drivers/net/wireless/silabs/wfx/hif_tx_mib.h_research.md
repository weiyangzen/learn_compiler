# Research: sources/linux/drivers/net/wireless/silabs/wfx/hif_tx_mib.h

## Purpose
`hif_tx_mib.h` declares typed helper functions for WFX firmware MIB configuration and counter reads.

## Important APIs/Data Structures
The API covers output power, beacon wakeup, RSSI thresholds, counters, MAC address, RX filters, beacon filters, operational mode, templates, MFP, Block Ack, association mode, retry policies, keepalive, ARP filtering, multi-TX confirmations, U-APSD, ERP, slot time, WEP key ID, and RTS threshold.

## Control Flow
Higher-level driver code calls these helpers instead of constructing MIB payloads directly. The implementation routes them through generic HIF MIB read/write commands.

## Dependencies
It includes kernel types and forward-declares WFX and HIF MIB structures. It relies on enums and structures from `hif_api_mib.h` being visible to implementations/callers where needed.

## Integration Points
This header is the shared configuration API for station, scan, main, debug, and data TX code.

## Risks
Callers must use the correct VIF/global scope; some helpers take `wfx_dev` and `vif_id`, others require `wfx_vif`. Wrong scope can configure the wrong firmware interface.

## Test/Build Signals
Signals include successful compilation of all MIB callers and runtime MIB confirmations under association/AP/scan workflows.
