# Research: sources/linux/drivers/infiniband/hw/hfi1/trace.c

## Purpose

`trace.c` is the implementation side of HFI1 trace support. It creates tracepoints by defining `CREATE_TRACE_POINTS`, provides helper parsers and formatters for 9B and 16B packet headers, formats extended InfiniBand/TID RDMA headers, decodes SDMA descriptor flags, exposes TID-entry field helpers, maintains a receive-context history formatter, and instantiates debug trace functions declared in `trace_dbg.h`.

## Important APIs/Data Structures

- Header length helpers: `hfi1_trace_packet_hdr_len()` and `hfi1_trace_opa_hdr_len()` select 9B or 16B extended header length calculations.
- Packet type helpers: `hfi1_trace_get_packet_l4_str()` and `hfi1_trace_get_packet_l2_str()` convert packet layer values into trace strings.
- BTH/LRH parsers: `hfi1_trace_parse_9b_bth()`, `hfi1_trace_parse_16b_bth()`, `hfi1_trace_parse_9b_hdr()`, and `hfi1_trace_parse_16b_hdr()` extract fields for trace entries.
- Formatters: `hfi1_trace_fmt_lrh()` formats LRH/16B common fields, and `hfi1_trace_fmt_rest()` formats BTH or 16B management fields.
- `parse_everbs_hdrs()` decodes extended headers for immediate data, RETH, AETH, DETH, IETH, atomic headers, and TID RDMA READ/WRITE/ACK/RESYNC headers.
- `parse_sdma_flags()` formats SDMA descriptor flags and optional AHG header metadata.
- `print_u32_array()` formats u32 arrays for trace output.
- `hfi1_trace_get_tid_ctrl()`, `hfi1_trace_get_tid_len()`, and `hfi1_trace_get_tid_idx()` decode expected-receive TID entries.
- `struct hfi1_ctxt_hist` plus `hfi1_trace_print_rsm_hist()` track and print a simple receive-context histogram.
- `__hfi1_trace_fn(...)` expansions instantiate debug helper functions such as `__hfi1_trace_DEBUG()` and `__hfi1_trace_TID()`.

## Control Flow

Tracepoint headers call these helpers from their `TP_fast_assign` and `TP_printk` paths. For packet headers, the flow is parse first, then format on print. 9B packets use IB LRH/BTH extraction; 16B bypass packets use OPA 16B header fields and either management packet QPNs or embedded BTH fields.

`parse_everbs_hdrs()` is driven by opcode. It skips normal extended header decoding for 16B fabric management packets, then switches over RC, UC, UD, atomic, and TID RDMA opcodes. For TID RDMA, it formats KDETH words, RETH/AETH fields, verbs QPNs, flow PSNs, TID flow QPNs, TID control/index/offset fields, and jkeys.

At the end of the file, debug trace functions are generated for each debug level declared by `trace_dbg.h`. These functions wrap varargs in `struct va_format` and call the generated tracepoint.

## Dependencies

- Includes `trace.h`, `exp_rcv.h`, and `ipoib.h`.
- Relies on header and opcode definitions from HFI1 and InfiniBand structures: `struct ib_header`, `struct hfi1_16b_header`, `struct hfi1_opa_header`, `struct hfi1_packet`, `struct ib_other_headers`, and `union ib_ehdrs`.
- Uses conversion/access helpers such as `ib_bth_get_*`, `hfi1_16B_get_*`, `EXP_TID_GET`, `KDETH_GET`, `mask_psn()`, `trace_seq_printf()`, and endian conversion helpers.
- Depends on tracepoint definitions included by `trace.h`; this file is the single compilation unit that emits the tracepoint objects.

## Integration Points

- `trace_ibhdrs.h` depends heavily on the packet parse and format helpers.
- TID trace headers use the TID-entry helper functions to print expected receive entries.
- TX trace support uses `parse_sdma_flags()` and `print_u32_array()`, even though the TX header is included indirectly through `trace.h`.
- Debug macros from `trace_dbg.h` are backed by the concrete functions emitted here.
- `hfi1_trace_print_rsm_hist()` backs the context histogram event in `trace_ctxts.h`.

## Risks

- Header length computation subtracts fixed base header sizes. Opcode table mismatches can cause truncated or overlong dynamic arrays in trace events.
- `parse_everbs_hdrs()` assumes the dynamic extended header payload matches the opcode being decoded; malformed packets can produce misleading trace output.
- TID RDMA formatting mixes little-endian KDETH fields and big-endian verbs fields, so endian mistakes are easy to introduce.
- The context histogram uses fixed 255 context buckets; context values outside that range are only represented by packet count, not a bucket increment.
- Because `CREATE_TRACE_POINTS` is defined here, including trace headers incorrectly elsewhere can cause duplicate tracepoint definitions.

## Test/Build Signals

- Build signals include successful tracepoint generation, no duplicate trace definitions, and matching prototypes with the listed trace headers that declare helpers implemented here.
- Runtime signals include readable traces for input/output headers, correct TID RDMA extended header strings, sensible SDMA flag strings, and monotonic context histogram packet counts.
- Packet-trace validation should include 9B, 16B IB-local/global, 16B management, RC/UC/UD headers, atomics, and all TID RDMA opcodes handled in the switch.
