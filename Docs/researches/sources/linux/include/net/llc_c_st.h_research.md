# Research: sources/linux/include/net/llc_c_st.h

## Purpose
This header defines the LLC Type 2 connection state-machine table shape. It names the connection states, defines transition records, and exposes the global state table used by the connection state processor.

## Important APIs/data structures
- State constants include `LLC_CONN_OUT_OF_SVC`, `LLC_CONN_STATE_ADM`, `SETUP`, `NORMAL`, `BUSY`, `REJ`, `AWAIT`, `AWAIT_BUSY`, `AWAIT_REJ`, `D_CONN`, `RESET`, `ERROR`, and `TEMP`.
- `NBR_CONN_STATES` declares the state table size, and `NO_STATE_CHANGE` marks transitions that keep the current state.
- `struct llc_conn_state_trans` contains an event detector, next-state value, optional event qualifier array, and action array.
- `struct llc_conn_state` contains the current-state identifier and a pointer to transition lists.
- `llc_conn_state_table[]` is the externally defined transition table.

## Control flow
The connection state processor uses the current `llc_sock` state to select a `struct llc_conn_state`, scans its transition pointers, calls the event function and qualifiers, then changes state or keeps it at `NO_STATE_CHANGE` before executing the transition action callbacks.

## Dependencies
This header includes `llc_c_ac.h` for action callback types and `llc_c_ev.h` for event and qualifier callback types. The actual table definition and processor live outside this header.

## Integration points
`llc_conn_state_process` from `llc_conn.h` is the primary consumer of the state table. The action functions declared in `llc_c_ac.h` and event/qualifier functions declared in `llc_c_ev.h` are wired together by table entries of the types declared here.

## Risks
State constants are protocol contracts; changing numeric values or `NBR_CONN_STATES` without updating table definitions can corrupt indexing. Transition arrays are pointer-based and externally defined, so missing terminators or mismatched function pointer arrays can produce incorrect transitions or crashes. The disconnected and connected states are interleaved by number, so tests must validate behavior rather than assuming numeric ordering.

## Test/build signals
Build signals include successful compilation of the external `llc_conn_state_table` against these structures. Runtime signals include state transitions for ADM, setup, normal data transfer, busy, reject, await acknowledgement, disconnect, reset, error, and temporary states, including transitions that intentionally return `NO_STATE_CHANGE`.
