# Research: sources/linux/drivers/net/ethernet/netronome/nfp/bpf/fw.h

## Purpose
This header defines the firmware ABI structures and constants used by the NFP BPF app. It isolates BPF capability TLVs, verifier type translations, fixed control-message element sizes, map control status codes, map request/reply layouts, and async BPF event message layout.

## Important APIs and Data Structures
`NFP_BPF_SCALAR_VALUE`, `NFP_BPF_MAP_VALUE`, `NFP_BPF_STACK`, and `NFP_BPF_PACKET_DATA` pin selected kernel verifier register types into firmware-facing numeric values so driver/FW ABI is not broken by kernel enum changes.

`enum bpf_cap_tlv_type` enumerates firmware capability TLVs: helper function addresses, `adjust_head`, maps, random support, queue select, `adjust_tail`, ABI version, and multi-entry control messages.

`struct nfp_bpf_cap_tlv_func`, `struct nfp_bpf_cap_tlv_adjust_head`, and `struct nfp_bpf_cap_tlv_maps` define TLV payloads parsed by the BPF app init path.

`enum nfp_bpf_cmsg_status` defines firmware result codes translated to Linux errnos by `cmsg.c`.

The map control-message structs (`cmsg_req_map_alloc_tbl`, `cmsg_reply_map_alloc_tbl`, `cmsg_req_map_free_tbl`, `cmsg_reply_map_free_tbl`, `cmsg_req_map_op`, `cmsg_reply_map_op`) all embed a CCM header or reply header and use big-endian fields for firmware communication.

`struct cmsg_bpf_event` describes asynchronous perf-event delivery: CCM header, CPU id, map pointer/id, data and packet sizes, followed by variable data.

## Control Flow
The header has no executable flow. Its definitions are consumed in three main flows: app startup parses capability TLVs, map management builds and validates control messages, and raw/control receive paths identify BPF event messages.

## Dependencies
It depends on `linux/bitops.h`, `linux/types.h`, and `../ccm.h` for `struct nfp_ccm_hdr` and CCM ABI versioning. All multi-byte message payload fields are explicitly little-endian for capability TLVs or big-endian for control messages, matching how firmware exposes each channel.

## Integration Points
`main.c` parses all capability TLV types and fills `struct nfp_app_bpf`. `cmsg.c` uses map message layouts and status codes. `offload.c` uses `struct cmsg_bpf_event` for perf-event output. `verifier.c` uses the verifier type constants in a build-time assertion for event-output argument encoding.

## Risks
This file is an ABI contract; field size, endian, or enum changes can break firmware compatibility. ABI v2 fixed `CMSG_MAP_KEY_LW`/`CMSG_MAP_VALUE_LW` sizing differs from ABI v3 capability-derived sizing, so consumers must select the right packing mode. Capability parsing must reject truncated TLVs because later offload decisions trust these fields.

## Test/Build Signals
Build signals are structure-field compatibility with all consumers and endian conversion warnings. Runtime signals include successful BPF capability parsing from `_abi_bpf_capabilities`, map control commands returning known `CMSG_RC_*` values, and async event messages passing header/version/length validation.
