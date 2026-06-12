# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mei/internal.h

## Purpose
`mei/internal.h` declares private helpers shared inside the iwlmei module for filtering received packets and adding packet data to an internal ring.

## Important APIs/Data Structures
- `iwl_mei_rx_filter()` receives an SKB, SAP out-of-band filters, and an output flag indicating whether the packet should pass to CSME.
- `iwl_mei_add_data_to_ring()` records SKB data, with `cb_tx` identifying whether it came from a callback TX path.
- It includes `sap.h`, so `struct iwl_sap_oob_filters` is the filter contract with the SAP protocol layer.

## Control Flow
The header only declares functions. The expected module flow is that the net RX handler calls the filter helper to decide host/user-space versus CSME handling, and selected packets are copied or recorded through the ring helper.

## Dependencies
It depends on UAPI Ethernet constants, Linux netdevice/SKB types, and the local SAP protocol definitions.

## Integration Points
These declarations are private to the MEI module built by `mei/Makefile`. They support the datapath described by public `iwl-mei.h`: CSME receives selected inbound traffic and DHCP/TX data while the normal netdev path remains active.

## Risks
Filter decisions affect packet visibility to user space and CSME. Incorrect handling can drop host traffic, leak traffic to CSME, or fail remote-management sessions. Ring insertion must account for SKB lifetime and context constraints in its implementation.

## Test/Build Signals
Build validates `main.o`/`net.o` users against these declarations and `sap.h`. Runtime signals include correct RX handler behavior, expected `pass_to_csme` decisions, and no SKB lifetime issues in packet ring handling.
