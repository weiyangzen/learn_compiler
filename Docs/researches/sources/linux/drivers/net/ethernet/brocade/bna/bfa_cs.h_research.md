# Research: sources/linux/drivers/net/ethernet/brocade/bna/bfa_cs.h

## Purpose
`bfa_cs.h` provides common services for the Brocade/QLogic BFA layer. In this subset it mainly supplies finite-state-machine helpers and a small wait-counter utility used by IOC, message queues, and BNA network objects.

## Important APIs/data structures
- `BFA_SM_TABLE` generates state-machine table types and `*_sm_to_state` lookup helpers for IOC, IOCPF, message queues, and BNA Ethernet/TX/RX objects.
- `bfa_fsm_state_decl`, `bfa_fsm_set_state`, `bfa_fsm_send_event`, and `bfa_fsm_cmp_state` are the core FSM macros.
- `struct bfa_wc` stores a resume callback, callback argument, and outstanding count.
- `bfa_wc_init`, `bfa_wc_up`, `bfa_wc_down`, and `bfa_wc_wait` implement a simple completion counter.

## Control flow
FSM users keep a function pointer in their object. `bfa_fsm_set_state` updates that pointer and immediately calls the new state's entry function. `bfa_fsm_send_event` invokes the current state function with an event. The wait counter starts with a held count, increments for outstanding work, decrements on completions, and calls `wc_resume` when the count reaches zero.

## Dependencies
The header includes `cna.h` and relies on forward declarations produced by `BFA_SM_TABLE`. Users must provide state functions, entry functions, event enums, and object structures matching the macro arguments.

## Integration points
`bfa_ioc.c` uses these macros heavily for IOC and IOCPF state transitions. BNA Ethernet, port, TX, RX, and message-queue modules share the same pattern, which keeps state-machine encoding and display lookup consistent across the driver.

## Risks
Macro-generated control flow is type-sensitive and can produce obscure compile errors if state names or entry functions do not match. `*_sm_to_state` assumes the table is terminated by a null state function; missing termination can overrun. The wait counter has no locking, so callers must serialize updates or use it only in safe contexts.

## Test/build signals
Build signals include successful compilation of all BFA/BNA state machines. Runtime signals include expected IOC and BNA object state transitions, no `bfa_sm_fault` paths on valid events, and wait-counter callbacks firing exactly once when outstanding work completes.
