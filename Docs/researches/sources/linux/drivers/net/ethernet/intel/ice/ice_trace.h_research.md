# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_trace.h

## Purpose
`ice_trace.h` defines ftrace tracepoints for the ice driver. It gives common driver code stable `ice_trace()` and `ice_trace_enabled()` wrappers and declares trace event classes for DIM, Tx/Rx cleanup, transmit submission/drop, Tx timestamp progression, eswitch bridge objects, and switch rule statistics.

## Important APIs/data structures
The main macros are `ice_trace(trace_name, args...)`, `ice_trace_enabled(trace_name)`, `DECLARE_EVENT_CLASS`, and `DEFINE_EVENT`. Event templates include `ice_rx_dim_template`, `ice_tx_dim_template`, `ice_tx_template`, `ice_rx_template`, `ice_rx_indicate_template`, `ice_xmit_template`, `ice_tx_tstamp_template`, `ice_esw_br_fdb_template`, `ice_esw_br_vlan_template`, `ice_esw_br_port_template`, and `ice_switch_stats_template`. Events bind to ice structures such as `ice_q_vector`, `dim`, `ice_tx_ring`, `ice_rx_ring`, Rx descriptors, `sk_buff`, eswitch bridge entries, VLANs, ports, and `ice_switch_info`.

## Control flow
This header is declarative. When included normally, it exposes tracepoint declarations; after the include guard it sets `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE` and includes `<trace/define_trace.h>` so the kernel tracing system can generate tracepoint definitions. Runtime code invokes `ice_trace(clean_tx_irq, ...)`, `ice_trace(clean_rx_irq, ...)`, and similar wrappers, which resolve to `trace_ice_*` symbols.

## Dependencies
It depends on Linux tracepoint infrastructure and `ice_eswitch_br.h` for bridge-specific trace structures. It also relies on the involved structures being visible in translation units that include it.

## Integration points
Tracepoints are used by `ice_txrx.c` and timestamp/eswitch bridge code to expose low-level driver events without adding ad hoc logging. The file integrates with kernel ftrace/perf tooling via the `TRACE_SYSTEM ice` namespace.

## Risks
Trace templates dereference nested members such as `q_vector->rx.rx_ring->netdev->name`; invalid or partially initialized objects at trace call sites could fault. Tracepoint field layouts are user-visible ABI-like diagnostics, so renaming or changing payloads can disrupt scripts. The unusual include guard is required for trace generation and must not be converted to a normal header guard.

## Test/build signals
Build signals include successful tracepoint code generation and no duplicate definition/link errors. Runtime signals include visible `/sys/kernel/tracing/events/ice/*` entries and trace output for Tx/Rx cleanup, xmit drops, timestamp events, eswitch bridge events, and switch statistics when enabled.
