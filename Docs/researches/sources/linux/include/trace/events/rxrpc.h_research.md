# Research: sources/linux/include/trace/events/rxrpc.h

## Purpose
This header defines the `rxrpc` trace event catalog for AF_RXRPC. It is a diagnostics surface for local endpoint, peer, bundle, connection, call, packet, ACK, timer, congestion, PMTU, RACK/TLP loss detection, and RxGK rekey behavior. The file is trace-only: it declares tracepoints and formatting helpers that let RxRPC core code emit stable trace records without embedding string formatting in protocol paths.

## Important APIs/data structures
The public APIs are the generated `trace_rxrpc_*()` functions from many `TRACE_EVENT()` declarations, including `rxrpc_local`, `rxrpc_peer`, `rxrpc_bundle`, `rxrpc_conn`, `rxrpc_client`, `rxrpc_call`, `rxrpc_skb`, `rxrpc_rx_packet`, `rxrpc_tx_packet`, `rxrpc_rx_ack`, `rxrpc_tx_ack`, `rxrpc_timer_*`, `rxrpc_congest`, `rxrpc_pmtud_*`, `rxrpc_rack_*`, `rxrpc_tlp_*`, and `rxrpc_rxgk_rekey`.

The header also exports many symbolic mapping tables via `TRACE_DEFINE_ENUM()` and `__print_symbolic()`: abort reasons, call poke reasons, SKB refcount traces, local/peer/bundle/connection/call lifecycle reasons, packet types, transmit phases, receive phases, ACK reasons, timer reasons, congestion states, PMTU probes, and RACK/TLP states. Payloads mostly use scalar IDs (`debug_id`, `call_id`, `cid`, `serial`, `seq`), refcounts, window/cwnd values, abort codes, timestamps, and reason enums.

## Control flow
At compile time, the Linux tracepoint preprocessor expands each event into typed call sites and trace metadata. At runtime, RxRPC code calls the generated functions at lifecycle transitions, packet ingress/egress, ACK processing, retransmission, timer mutation, and congestion-control decisions. Each event copies only the provided values into trace entries, then `TP_printk()` renders IDs and enum symbols for ftrace/perf readers.

## Dependencies
The header depends on `<linux/tracepoint.h>` for trace macros and `<linux/errqueue.h>` for socket error constants used in ICMP/error traces. It assumes RxRPC-specific enums and structures are visible in the C files that include it before tracepoint use. The final `<trace/define_trace.h>` include must remain outside the include guard so trace definitions are emitted once.

## Integration points
This file integrates with AF_RXRPC implementation files under networking and with ftrace/perf/BPF consumers that subscribe to `rxrpc:*`. It is the trace ABI for correlating packet serial numbers, call IDs, connection IDs, local/peer debug IDs, ACK windows, RTT samples, and loss detection state across RxRPC protocol code.

## Risks
The header is large and tightly coupled to RxRPC enum names; renaming protocol reasons without updating mappings can break builds or degrade trace readability. Dynamic trace fields must not dereference unstable objects after call-site lifetime. Tracepoint ABI names and fields are user-visible, so changing them can break scripts. High-frequency packet events can add overhead when enabled.

## Test/build signals
Build signals are successful preprocessing of the trace header, no duplicate `TRACE_SYSTEM`/include guard problems, and successful generation of `trace_rxrpc_*` symbols. Runtime signals are readable `/sys/kernel/tracing/events/rxrpc/*/format` files and coherent traces during RxRPC traffic, especially matching packet serials, ACKs, retransmissions, timers, and congestion events.
