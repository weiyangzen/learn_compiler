# Research: sources/linux/include/net/sctp/command.h

## Purpose
This header defines the command sequence language used by the SCTP state machine to return side effects from state functions.

## Important APIs/data structures
- `enum sctp_verb` enumerates side effects such as creating/deleting associations, changing state, generating chunks/events, processing SACK/FWDTSN/OPERR, starting/stopping timers, retransmitting, reporting errors, and updating keys.
- `union sctp_arg` carries typed command payloads.
- `SCTP_ARG_CONSTRUCTOR()` generates inline constructors such as `SCTP_CHUNK()`, `SCTP_ASOC()`, `SCTP_TRANSPORT()`, and `SCTP_STATE()`.
- `struct sctp_cmd` pairs a verb with an argument; `struct sctp_cmd_seq` is a fixed stack of commands.

## Control flow
State functions initialize a command sequence with `sctp_init_cmd_seq()`, push commands using `sctp_add_cmd_sf()`, and the state-machine executor consumes them using `sctp_next_cmd()`. Commands are stored backwards in the fixed array, simplifying overflow detection with `BUG_ON()`.

## Dependencies
The header includes SCTP constants and structures. It references association, transport, chunk, packet, SACK, bind address, data message, timeout, and state types.

## Integration points
It is the boundary between declarative SCTP state functions in `sm.h` and imperative side-effect execution in the state-machine core. It also gives primitive handlers a common way to request timers, retransmission, ULP events, and association mutation.

## Risks
`SCTP_MAX_NUM_COMMANDS` is fixed at 20; state functions that exceed it trigger `BUG_ON()`. Command argument type must match the verb expected by the executor. Backwards storage makes direct array iteration error-prone unless using `sctp_next_cmd()`.

## Test/build signals
Build coverage comes from all SCTP state-machine code. Runtime signals include association setup, shutdown, retransmission timers, AUTH events, SACK/FWDTSN handling, and stress cases with many generated commands.
