# Research: sources/linux/include/net/llc_pdu.h

## Purpose
This header defines LLC PDU wire-format constants, packed header structures, field accessors, and inline builders/decoders for Type 1 and Type 2 LLC frames. It is the low-level encoding and parsing contract for UI, XID, TEST, I, S, U, and FRMR PDUs.

## Important APIs/data structures
- Length constants distinguish I/S headers, U headers, and U+XID headers.
- SAP constants define global, null, management, and route-related SAPs plus SAP bit masks for group/individual DSAP and command/response SSAP.
- PDU type macros identify I, S, U, and private U_XID formats.
- U-format constants identify UI, XID, TEST, SABME, DISC, UA, DM, and FRMR commands/responses and P/F bit handling.
- XID constants define format ID, class/type bits, and receive-window encoding.
- Type 2 sequence and S-PDU macros decode Ns, Nr, P/F, RR, REJ, and RNR.
- FRMR macros fill rejected control, send/receive variables, command/response bit, and invalidity indicators.
- `struct llc_pdu_sn`, `struct llc_pdu_un`, `struct llc_xid_info`, and `struct llc_frmr_info` are packed wire structures.
- Inline helpers include `llc_pdu_sn_hdr`, `llc_pdu_un_hdr`, `llc_pdu_header_init`, address/SAP decoders, UI/TEST/XID builders, and declared builders for DISC, I, REJ, RNR, RR, SABME, DM, FRMR, and UA.

## Control flow
Transmit code reserves/pushes an LLC header with `llc_pdu_header_init`, fills DSAP/SSAP and command/response state, then calls a format-specific initializer for UI, TEST, XID, Type 2 commands, or responses. Receive code maps the network header to packed LLC structures, masks DSAP/SSAP control bits, classifies the control field as I/S/U, and extracts P/F, Ns, and Nr values for event classification.

## Dependencies
The header depends on Ethernet header helpers and address sizing from `linux/if_ether.h`, skb network-header access, `skb_push`, `skb_put`, byte-order helpers, and packed kernel integer types.

## Integration points
Connection actions in `llc_c_ac.h` use the declared Type 2 PDU builders. SAP actions in `llc_s_ac.h` use UI, XID, and TEST builders. Event classifiers in `llc_c_ev.h` and `llc_s_ev.h` depend on these macros to classify inbound frames. `llc.h` and `llc_sap.h` use the address/SAP fields for dispatch and packet construction.

## Risks
Packed wire structures and direct casts require correct skb network-header positioning and sufficient linear data. Several macros read or write multi-byte control fields directly, so alignment and endian expectations matter. `PDU_GET_NEXT_Vr` uses bit masking for modulo behavior and must be validated against LLC sequence rules. TEST response copying calculates payload size from Ethernet length and assumes the input frame is well formed.

## Test/build signals
Build signals include successful compilation of packed-structure casts and all declared PDU builder implementations. Runtime tests should cover UI, XID command/response, TEST command/response with payload, I/S/U classification, SAP bit masking, command/response bit handling, P/F decoding and setting, Ns/Nr extraction, FRMR info generation, and malformed or short skb handling by callers.
