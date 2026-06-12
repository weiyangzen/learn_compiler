# Research: sources/linux/include/net/nfc/llc.h

## Purpose
Declares the NFC logical link control layer used between an HCI device and a physical driver, including NOP and SHDLC transport names.

## Important APIs/Data Structures
`nfc_llc_allocate`, `nfc_llc_free`, `nfc_llc_start`, `nfc_llc_stop`, `nfc_llc_rcv_from_drv`, `nfc_llc_xmit_from_hci`, and callback typedefs for receive, transmit, and failure reporting.

Source inventory: 1 structs, 0 enums, 3 callback typedefs, 2 macros, and 10 function declarations or inline helpers. Representative structs: `nfc_llc`. Representative enums: none found in this header. Representative macros: `LLC_NOP_NAME`, `LLC_SHDLC_NAME`. Representative functions/helpers: `void`, `int`, `nfc_llc_allocate`, `nfc_llc_free`, `nfc_llc_start`, `nfc_llc_stop`, `nfc_llc_rcv_from_drv`, `nfc_llc_xmit_from_hci`, `nfc_llc_init`, `nfc_llc_exit`.

## Control Flow
The HCI layer allocates an LLC by name, starts it, forwards outbound HCI SKBs to the driver, and receives inbound driver SKBs back into the HCI core through the registered receive callback.

## Dependencies
The header includes `<net/nfc/hci.h>`, `<linux/skbuff.h>`. Its include guard is `__NFC_LLC_H_`. No major conditional compilation branch is visible in this header.

## Integration Points
Sits under `nfc_hci_dev` and above controller transport drivers, with SHDLC or NOP selected by name during device setup.

## Risks
The callbacks transfer SKB ownership across layers. Start/stop ordering and failure propagation must be honored or HCI may retain live command state after the transport fails.

## Test/Build Signals
Useful signals are successful compilation of translation units that include `sources/linux/include/net/nfc/llc.h`, sparse or compiler warnings around the inline helpers and packed structures, and subsystem-specific build coverage for any config-gated branches. For ABI-style headers, additional confidence comes from netlink, packet-format, or driver tests that exercise the declared constants and structures without changing their numeric values or layout.
