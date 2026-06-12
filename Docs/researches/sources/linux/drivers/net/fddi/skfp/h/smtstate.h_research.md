# Research: sources/linux/drivers/net/fddi/skfp/h/smtstate.h

## Purpose
This header defines exported SMT state constants and state snapshot structures. It is used to report PCM, CFM, ECM, and RMT state to callers without exposing all internal state-machine data.

## Important APIs/Data Structures
When `KERNEL` is not defined, the header defines PCM states `PC0_OFF` through `PC9_MAINT`, PCM modes `PM_NONE`, `PM_PEER`, `PM_TREE`, port types `TA`/`TB`/`TS`/`TM`/`TNONE`, CFM states, ECM states, and RMT states.

`struct pcm_state` captures per-port type, PCM state, mode, neighbor, BS/LS flags, LCT failure count, received line state, and signaling bits. `struct smt_state` contains a `pcm_state[NUMPHYS]` array.

## Control Flow
The header has no executable flow. State collection code fills `struct smt_state` from `struct s_smc`, and callers can inspect the stable snapshot. Kernel C files that define `KERNEL` before including the header avoid duplicate internal state constant definitions from `cmtdef.h`.

## Dependencies
It requires `NUMPHYS` from `cmtdef.h` for `struct smt_state`. It is included by `cmtdef.h` and directly by CFM/ECM with `KERNEL` defined.

## Integration Points
`cfm.c` and `ecm.c` include this header for state naming consistency while relying on internal constants from `cmtdef.h`. Public or OS-specific status code can use `pcm_get_state()` with `struct smt_state` to report per-port PCM status.

## Risks
The `KERNEL` guard means constants may or may not be defined depending on include context; incorrect ordering can cause missing or duplicate definitions. State values must remain synchronized with MIB state encodings and the internal constants in `cmtdef.h`. `struct smt_state` size changes with `NUMPHYS`, affecting any ABI-like consumers.

## Test/Build Signals
Build should validate both kernel-internal include paths and non-kernel state-reporting consumers. Runtime tests should compare `pcm_get_state()` snapshots against active PCM state transitions and verify CFM/ECM/RMT numeric state reporting matches MIB values.
