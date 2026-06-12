# Research: sources/linux/tools/perf/util/intel-pt-decoder/intel-pt-pkt-decoder.c

## Purpose
`intel-pt-pkt-decoder.c` decodes raw Intel PT bytes into normalized packet records and formats those packets for diagnostics. It is the byte parser used by the higher-level Intel PT control-flow decoder.

## Important APIs/Data Structures
`packet_name[]` maps `enum intel_pt_pkt_type` values to display strings. Many small `intel_pt_get_*()` helpers decode packet-specific lengths, count fields, payloads, and type variants. Public functions are `intel_pt_pkt_name()`, `intel_pt_get_packet()`, `intel_pt_upd_pkt_ctx()`, and `intel_pt_pkt_desc()`.

`struct intel_pt_pkt` is filled with packet type, count, and payload. `enum intel_pt_pkt_ctx` is updated to distinguish BIP packets inside 4-byte or 8-byte block contexts.

## Control Flow
`intel_pt_get_packet()` calls `intel_pt_do_get_packet()`, which first handles BIP if block context allows it, then dispatches by the leading byte. It recognizes PAD, short TNT, extended packets, CYC, TIP/TIP.PGE/TIP.PGD/FUP, MODE, TSC, and MTC encodings. Extended dispatch handles long TNT, PIP, TraceSTOP, CBR, VMCS, OVF, PSB, PSBEND, TMA, MNT, PTWRITE, EXSTOP, MWAIT, power packets, BBP/BEP, CFE, and EVD. On successful decode, trailing zero padding can be consumed up to an 8-byte boundary and context is updated.

`intel_pt_pkt_desc()` formats each decoded packet according to packet semantics, including TNT taken/not-taken strings, IP/no-IP markers, MODE fields, PIP NR bit, power-state fields, block item IDs, CFE vectors, and EVD payloads.

## Dependencies
The implementation depends on stdio/string, endian and byteswap support, Linux kernel/compiler helpers, unaligned little-endian accessors, and `intel-pt-pkt-decoder.h`.

## Integration Points
The higher-level decoder consumes decoded packets for state transitions and timing. The logging layer calls `intel_pt_pkt_desc()` for trace logs. Snapshot and fast-forward helpers rely on accurate PSB and TSC packet parsing.

## Risks
Intel PT packet encoding is dense; small dispatch or length mistakes can desynchronize the entire trace. BIP/TNT ambiguity makes context handling critical. Endian conversion and unaligned payload reads must remain correct across hosts. Description formatting must stay synchronized with packet enum additions.

## Test/Build Signals
Packet unit tests should include valid and invalid encodings for all packet families, minimum-length and truncated buffers, endian-sensitive payloads, context transitions for BBP/BIP/BEP, padding consumption, PSB strings, and formatted descriptions for every enum value.
