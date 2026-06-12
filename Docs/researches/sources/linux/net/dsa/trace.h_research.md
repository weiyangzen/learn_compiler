# Research: sources/linux/net/dsa/trace.h

## Purpose
This header declares DSA tracepoints for FDB, MDB, LAG FDB, and VLAN hardware/refcount operations. It provides structured observability for switchdev object programming, reference-count changes, and delete-not-found cases.

## Important APIs/Data Structures
- `TRACE_SYSTEM dsa` names the trace subsystem.
- `DSA_DB_BUFSIZ` sizes the formatted database context string.
- Event classes include `dsa_port_addr_op_hw`, `dsa_port_addr_op_refcount`, `dsa_port_addr_del_not_found`, `dsa_vlan_op_hw`, and `dsa_vlan_op_refcount`.
- Concrete events include FDB/MDB add/delete hardware operations, refcount bumps/drops, LAG FDB operations, VLAN add/delete hardware operations, VLAN refcount events, and VLAN delete-not-found.

## Control Flow
- This header uses Linux tracepoint macros to define event payloads, assignment logic, and print formats.
- Event classes factor common field layouts, while `DEFINE_EVENT()` creates specific tracepoints.
- The bottom of the file overrides `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE`, then includes `trace/define_trace.h` outside the include guard as required by tracepoint infrastructure.

## Dependencies
- Includes DSA, switchdev, Ethernet, bridge, refcount, and tracepoint headers.
- Depends on formatter helpers `dsa_db_print()` and `dsa_port_kind()` implemented in `trace.c`.

## Integration Points
- Called by DSA code that programs or refcounts FDB/MDB/VLAN entries.
- Provides trace events that can be enabled through the kernel tracing subsystem to debug switch offload state.

## Risks
- Tracepoint field layouts are ABI-like for tracing users; renaming or removing fields can break scripts.
- `TP_printk()` strings omit some stored fields such as `err` for VLAN hardware events, so consumers needing error values may need raw fields.
- Any mismatch between declarations here and helper definitions in `trace.c` breaks tracepoint compilation.

## Test/Build Signals
- Build signal is successful compilation of the trace include pattern with a single `CREATE_TRACE_POINTS` user.
- Runtime tests should enable representative events and verify expected fields for FDB, MDB, LAG, and VLAN operations.
