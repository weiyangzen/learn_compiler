# Research: sources/linux/drivers/char/ipmi/ipmi_kcs_sm.c

## Purpose
Implements the KCS system-interface state machine used by `ipmi_si` for host-side IPMI access. It encodes the IPMI-spec KCS write/read/error-recovery sequence in a transport-neutral form over abstracted status/data I/O callbacks.

## Important APIs/Data Structures
- `struct si_sm_data`: KCS state, `si_sm_io` backend, write/read buffers and cursors, timeout state, truncation flag, and error retry count.
- State enum `kcs_states`: idle, start/write/read phases, multi-stage abort recovery, and `KCS_HOSED`.
- Core handlers exported through `kcs_smi_handlers`:
  - `init_kcs_data()`
  - `start_kcs_transaction()`
  - `get_kcs_result()`
  - `kcs_event()`
  - `kcs_detect()`
- Helper routines: `check_ibf()`, `check_obf()`, `start_error_recovery()`, `restart_kcs_transaction()`.

## Control Flow
- `start_kcs_transaction()` validates message size, copies the request into the local buffer, resets cursor/timeout state, and moves to `KCS_START_OP`.
- `kcs_event()` reads the status register, globally waits for IBF clearance, then advances a spec-shaped state machine:
  - enter write mode with `KCS_WRITE_START`
  - stream data bytes, ending with `KCS_WRITE_END`
  - switch to read mode and drain response bytes while issuing `KCS_READ_BYTE`
  - finish when the controller returns to idle
- Protocol anomalies or timeouts trigger a staged abort flow (`KCS_ERROR0..3`) and eventually a transaction restart or `SI_SM_HOSED`.
- `get_kcs_result()` copies the accumulated response and forces `IPMI_ERR_MSG_TRUNCATED` if necessary.

## Dependencies
- `ipmi_si_sm.h`, IPMI completion-code definitions, jiffies/timekeeping, and a backend that supplies KCS status/data port access.

## Integration Points
- Built into `ipmi_si.o` and selected when the system-interface layer uses KCS.
- Provides the transport-specific logic beneath the OpenIPMI message handler.

## Risks
- Timeout and state transitions are highly sensitive to hardware quirks; recovery logic is intentionally defensive but complex.
- Response truncation is handled by discarding excess bytes and overwriting the completion code position with `IPMI_ERR_MSG_TRUNCATED`.
- `KCS_HOSED` reinitializes state and returns `SI_SM_HOSED`, pushing failure handling up the stack.

## Test/Build Signals
- Build inclusion is controlled by `CONFIG_IPMI_SI`.
- Runtime debugging with `kcs_debug` is the primary visibility into state progression, timeouts, and abort recovery.
