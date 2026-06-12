# Research: sources/linux/net/sctp/objcnt.c

## Purpose

`objcnt.c` provides SCTP debug object counters and exposes them through procfs. It lets developers inspect live raw allocation counts for selected SCTP object types.

## Important APIs/Data Structures

- `SCTP_DBG_OBJCNT(...)` declares atomic counters for `sock`, `ep`, `transport`, `assoc`, `bind_addr`, `bind_bucket`, `chunk`, `addr`, `datamsg`, and `keys`.
- `sctp_dbg_objcnt[]` maps labels to counter pointers through `SCTP_DBG_OBJCNT_ENTRY(...)`.
- `sctp_objcnt_seq_show()` formats one counter per seq-file row.
- `sctp_objcnt_seq_start()`, `sctp_objcnt_seq_next()`, and `sctp_objcnt_seq_stop()` implement simple array iteration for procfs.
- `sctp_dbg_objcnt_init()` creates the `sctp_dbg_objcnt` proc entry under the per-net SCTP proc directory.

## Control Flow

During per-net SCTP default initialization, `sctp_dbg_objcnt_init()` is called after procfs setup. Reads of the proc entry iterate over the static counter table by index and print each label with its current atomic count.

## Dependencies

The file depends on debug counter macros and procfs setup from SCTP core headers. It assumes `net->sctp.proc_net_sctp` has already been created by `sctp_proc_init()` when procfs is enabled.

## Integration Points

- Called from `sctp_defaults_init()` in `protocol.c`.
- Counters are incremented/decremented by allocation/free sites elsewhere through SCTP debug object-count macros.
- Complements `/proc/net/sctp/snmp` by exposing implementation object counts rather than protocol MIB counters.

## Risks

This is debug instrumentation, so its main risk is stale or misleading counters if allocation paths are not consistently instrumented. Proc creation failure is non-fatal and only warns, so diagnostics may be unavailable without affecting SCTP operation.

## Test/Build Signals

Build coverage depends on SCTP plus procfs/debug-counter macro availability. Runtime validation is reading `/proc/net/sctp/sctp_dbg_objcnt` and checking that counters change after opening sockets, creating associations, sending data, and closing sockets.
