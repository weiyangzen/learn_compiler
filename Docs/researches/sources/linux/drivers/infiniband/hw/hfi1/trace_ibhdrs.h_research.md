# Research: sources/linux/drivers/infiniband/hw/hfi1/trace_ibhdrs.h

## Purpose

`trace_ibhdrs.h` declares tracepoints for HFI1 input and output packet headers. It captures 9B and 16B LRH/BTH fields, selected 16B management QPN fields, dynamic extended headers, and formatted opcode-specific extended header data.

## Important APIs/Data Structures

- `TRACE_SYSTEM hfi1_ibhdrs` names this trace family.
- `show_ib_opcode()` maps RC, UC, UD, CNP, and TID RDMA opcodes to symbolic names.
- Helper prototypes implemented in `trace.c` include header-length helpers, BTH/LRH parsers, LRH/rest formatters, packet layer string helpers, and `parse_everbs_hdrs()`.
- `DECLARE_EVENT_CLASS(hfi1_input_ibhdr_template)` captures input packet fields from `struct hfi1_packet`.
- `DEFINE_EVENT(input_ibhdr)` instantiates the input event.
- `DECLARE_EVENT_CLASS(hfi1_output_ibhdr_template)` captures output packet fields from `struct hfi1_opa_header`.
- `DEFINE_EVENT(pio_output_ibhdr)`, `DEFINE_EVENT(ack_output_ibhdr)`, and `DEFINE_EVENT(sdma_output_ibhdr)` instantiate output events for different send paths.
- Dynamic array `ehdrs` stores opcode-dependent extended headers whose length is computed by `hfi1_trace_packet_hdr_len()` or `hfi1_trace_opa_hdr_len()`.

## Control Flow

For input packets, `TP_fast_assign` records the receive packet type, determines whether the packet is 16B bypass or 9B, parses LRH/16B fields, parses BTH fields when present, handles 16B management packets specially, and copies the extended headers into the dynamic array. `TP_printk` then calls `hfi1_trace_fmt_lrh()`, `hfi1_trace_fmt_rest()`, and `__parse_ib_ehdrs()` to produce a single decoded line.

For output packets, the flow is parallel but starts from `struct hfi1_opa_header`. It selects 16B or 9B layout using `hdr_type`, derives `ohdr`, parses fields, copies extended headers when not a 16B management packet, and prints through the same formatter helpers.

## Dependencies

- Includes Linux tracepoint and trace sequence headers plus `hfi.h`.
- Uses `show_packettype()` from `trace.h`.
- Depends on `trace.c` implementations for every declared parser/formatter.
- Uses HFI1/IB header structures, 16B accessors, BTH accessors, opcode constants, and trace dynamic array helpers.

## Integration Points

- Receive paths can emit `input_ibhdr` after packet classification.
- PIO, ACK, and SDMA send paths can emit the corresponding output header events.
- TID RDMA debugging depends on this file because `show_ib_opcode()` and `parse_everbs_hdrs()` know TID RDMA opcodes and extended headers.

## Risks

- The event copies extended headers based on computed length; wrong opcode/length mapping can cause misleading trace data.
- 16B management packets have no BTH and must avoid copying from a null `ohdr`; both input and output events special-case this.
- The file decodes many fields in trace fast paths, so changes to packet layout helpers can silently alter trace interpretation.
- Dynamic arrays increase trace payload size for packets with extended headers.

## Test/Build Signals

- Build signals include matching helper prototypes in `trace.c`, valid opcode constants, and successful trace macro expansion.
- Runtime signals include correct decoding for input and output 9B packets, 16B packets, 16B management packets, and TID RDMA headers with nonzero extended header length.
