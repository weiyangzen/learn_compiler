# Research: sources/linux/include/trace/events/fsi_master_ast_cf.h

## Purpose
`fsi_master_ast_cf.h` defines tracepoints for the ASPEED AST CF FSI master coprocessor command path and wire-command encoding decisions.

## Important APIs/data structures
- `TRACE_SYSTEM` is `fsi_master_ast_cf`.
- Trace events: `fsi_master_acf_copro_command`, `fsi_master_acf_send_request`, `fsi_master_acf_copro_response`, `fsi_master_acf_crc_rsp_error`, `fsi_master_acf_poll_response_busy`, `fsi_master_acf_cmd_abs_addr`, `fsi_master_acf_cmd_rel_addr`, `fsi_master_acf_cmd_same_addr`
- Event classes/templates: No reusable event class is declared; events are defined directly.
- Events carry master index, coprocessor op, request message and bit counts, response tag/CRC/data, poll/CRC errors, and absolute/relative/same-address command encodings.

## Control flow
The driver traces command submission, low-level request serialization, coprocessor responses, and special address command choices; error events mark busy polling or CRC failures.

## Dependencies
- Direct includes: `linux/tracepoint.h`, `trace/define_trace.h`
- Uses `linux/tracepoint.h`; arguments come from the AST CF FSI master command builder and coprocessor response parser.

## Integration points
Integrated with the AST CF FSI master implementation to correlate high-level FSI transactions with coprocessor command framing.

## Risks
Bit-count and command-encoding traces must match hardware protocol packing; otherwise the trace can lead debugging toward the wrong wire representation.

## Test/build signals
Compile coverage verifies trace prototypes; runtime validation is enabling `events/fsi_master_ast_cf/*` during AST CF transfers and observing request/response pairs.
