# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfp_net_ctrl.c

## Purpose
This file parses TLV capability records from the NFP vNIC control BAR and initializes default capability values.

## Important APIs and Data Structures
- `nfp_net_tlv_caps_parse()` is the public parser for `struct nfp_net_tlv_caps`.
- `nfp_net_tlv_caps_reset()` sets defaults for ME frequency and legacy mailbox location/length.
- `nfp_net_tls_parse_crypto_ops()` parses crypto/TLS capability TLVs and records operation bits, enable offset, and RX stream-scan mode.
- Parsed fields include `me_freq_mhz`, mailbox offset/length, representor capabilities, common-control-message types, crypto ops, vNIC stats offset/count, and TLS resync behavior.

## Control Flow
Parsing starts at `NFP_NET_CFG_TLV_BASE`, resets defaults, and exits early when the first header is zero. It then iterates TLVs until an empty END TLV. For each TLV it validates length granularity and BAR bounds, dispatches by type, stores recognized values, warns on experimental or misaligned optional entries, ignores unknown non-required types, and fails on unknown required types or malformed END/length values.

## Dependencies
It depends on Linux bitfield, device logging, MMIO reads, `nfp_net_ctrl.h` constants, and `nfp_net.h` for the capability struct declaration.

## Integration Points
`nfp_net_alloc()` calls this parser after selecting datapath ops and before mailbox/common-control-message allocation. The parsed values drive mailbox helpers, coalescing calculations, crypto/TLS support, representor capabilities, and stats layout in common net code.

## Risks
Malformed firmware TLVs can fail vNIC allocation. `vnic_stats_cnt = length / 10` is unusual because stats are commonly wider than 10 bytes; consumers must agree with this ABI. Crypto-op TLV precedence intentionally ignores the legacy crypto TLV if RX stream-scan has already been parsed.

## Test and Build Signals
Tests should cover empty TLV defaults, valid ME frequency/mailbox/crypto/repr/stats TLVs, malformed lengths, oversized BAR traversal, required unknown TLVs, END TLV validation, and old firmware using default mailbox values.
