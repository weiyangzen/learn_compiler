# Research: sources/linux/drivers/bus/mhi/ep/sm.c

## Purpose
Encapsulates the MHI endpoint state machine rules for legal state transitions and the concrete MMIO-visible transitions to READY, M0, and M3.

## Important APIs/data structures
- `mhi_ep_check_mhi_state()`: validates whether a requested next state is legal from the current state.
- `mhi_ep_set_mhi_state()`: writes the new state to `MHISTATUS`, handles READY/SYS_ERR bits, and rejects unsupported M1/M2.
- `mhi_ep_set_m0_state()`: transitions to M0, resumes channels when needed, and sends state/EE events.
- `mhi_ep_set_m3_state()`: transitions to M3, suspends channels, and sends a state-change event.
- `mhi_ep_set_ready_state()`: verifies the host-visible reset state and then publishes READY.

## Control flow
- Transition validation allows:
  - SYS_ERR from any state
  - READY only from RESET
  - M0 from M3 or READY
  - M3 from M0
- `mhi_ep_set_mhi_state()` rejects unsupported M1/M2 with `-EOPNOTSUPP`, writes the new state into endpoint MMIO, updates cached controller state, and sets READY or SYS_ERR status bits when appropriate.
- `mhi_ep_set_m0_state()` takes `state_lock`, optionally resumes channels, switches state, sends an M0 state-change event, and if coming from READY also sends an AMSS execution-environment event.
- `mhi_ep_set_m3_state()` takes the same lock, switches to M3, suspends channels, and emits the state-change event.
- `mhi_ep_set_ready_state()` first checks that the host still reports RESET and not READY, then moves the endpoint to READY.

## Dependencies
- Endpoint MMIO helpers from `mmio.c`.
- Event senders and channel suspend/resume helpers implemented in `main.c`.
- Shared state enums and `mhi_state_str()` from `common.h`.

## Integration points
- `main.c` uses these helpers in queued state-work processing, initial power-up, and SYS_ERR handling.
- The host-visible state bits written here are consumed by the remote MHI host stack.

## Risks
- Only a subset of MHI states is supported; hosts expecting M1/M2 semantics will receive `-EOPNOTSUPP` behavior.
- The legality table is intentionally narrow, so any protocol extension must update this file or transitions will be rejected.
- Failure to send follow-up events after state writes can leave host and endpoint views inconsistent.

## Test/build signals
- Runtime validation is visible through logs for illegal transitions and successful READY/M0/M3 negotiation with a host.
- No direct tests exist; behavior is observed through endpoint bring-up and suspend/resume transitions.
