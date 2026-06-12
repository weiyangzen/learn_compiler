# Research: sources/linux/drivers/scsi/libfc/fc_elsct.c

## Purpose
Provides the common libfc helper for sending Extended Link Service and Common Transport frames.

## Important APIs/Data Structures
Exports `fc_elsct_send` and `fc_elsct_init`, and provides `fc_els_resp_type` for response diagnostics. It uses `struct fc_lport`, `struct fc_frame`, `struct fc_seq`, Fibre Channel R_CTL/type values, CT headers, and helper encoders from `fc_encode.h`.

## Control Flow
`fc_elsct_send` classifies the opcode as ELS or CT, fills the payload through `fc_els_fill` or `fc_ct_fill`, fills the FC frame header with request control bits, and sends the frame on a new exchange through `fc_exch_seq_send`. If encoding fails, the frame is freed and no sequence is returned. Initialization installs the default send helper into the local port template if a low-level driver has not provided one.

## Dependencies
Depends on libfc exchange sequencing, frame helpers, Fibre Channel ELS/CT/name-server definitions, unaligned access helpers, and the payload builders in `fc_encode.h`.

## Integration Points
Used by discovery, lport login/registration, rport management, and FDMI/name-server code to issue protocol requests without duplicating header and exchange setup. Low-level drivers can override `lport->tt.elsct_send`.

## Risks
Opcode classification controls destination rewriting for CT requests; wrong classification would generate invalid FC frames. Callers must allocate a payload-sized frame before calling. Response-type reporting only classifies high-level accept/reject/error categories and does not validate full payload semantics.

## Test/Build Signals
Build with libfc. Validate ELS requests such as FLOGI/PLOGI/PRLI/SCR and CT requests such as GPN_FT/GPN_ID/RFT_ID, failed encoder cleanup, exchange timeout callback delivery, and `fc_els_resp_type` strings for error pointers, ELS accept/reject, CT accept/reject, short CT, and non-ELS/CT frames.
