# Research: sources/linux/include/rdma/ib_hdrs.h

## Purpose
`ib_hdrs.h` defines packed InfiniBand wire-header structures and inline accessors for LRH, BTH, DETH, RETH, AETH, atomic, and TID RDMA extension fields. It is used by packet parsing and construction code that needs exact on-wire layout.

## Important APIs/Data Structures
- Constants define NAK codes, BTH flag masks, GRH fields, AETH fields, congestion bits, and packet field masks.
- `struct ib_reth`, `struct ib_atomic_eth`, `union ib_ehdrs`, `struct ib_other_headers`, and `struct ib_header` model packed transport headers.
- Unaligned 64-bit access helpers include `ib_u64_get()`, `ib_u64_put()`, and RETH/atomic-specific getters/setters.
- Inline accessors read LRH LNH/SC/SL/LIDs/link version, UD Q_Key/SQPN, and BTH opcode, pad, P_Key, QPN, PSN, ack request, migration, solicited, FECN/BECN, and transport version.

## Control Flow
Packet-processing code casts or copies wire data into the packed structures, then uses inline helpers to safely extract fields with endian conversion and unaligned access handling. Construction paths use the put helpers for unaligned 64-bit payload fields.

## Dependencies
The header depends on Linux types, unaligned access helpers, `rdma/ib_verbs.h`, and `rdma/tid_rdma_defs.h`.

## Integration Points
It is a low-level dependency for RDMA drivers and protocol code that inspect receive packets, generate acknowledgements, handle congestion notification packets, or support TID RDMA extensions.

## Risks
The structures are packed and contain potentially unaligned 64-bit fields; direct dereference outside provided helpers can break on strict-alignment architectures. Field masks require correct endian conversion. There is a duplicate `IB_SL_SHIFT` definition, harmless but a maintenance signal.

## Test/Build Signals
Build signals include drivers compiling packet parsers against these definitions. Runtime or unit signals include known-packet decode tests, endian-sensitive field extraction, alignment-safe access on strict architectures, and correct handling of CNP and NAK opcodes.
