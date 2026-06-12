# Research: sources/linux/drivers/net/fddi/skfp/srf.c

## Purpose

This file implements SMT Status Report Frame (SRF) support. It maps MIB conditions/events to event-condition records, runs the SRF holdoff/reporting state machine, and builds multicast SRF frames containing the parameters that must be reported.

## Important APIs/Data Structures

- `smt_init_evc` initializes `smc->evcs` from `evc_inits` and binds each event/condition to the relevant MIB flag or multiple-event flag.
- `smt_srf_event(struct s_smc *smc, int code, int index, int cond)` is the SRF state-machine entry point used by other SMT code.
- `struct s_srf_evc` tracks event code, MIB index, parameter ID, report-required state, and pointers to condition/multiple flags.
- `smc->srf` stores SRF state (`SR0_WAIT`, `SR1_HOLDOFF`, `SR2_DISABLED`), thresholds, timestamps, and pending-report state.
- `smt_send_srf` constructs the outbound `SMT_SRF` announce frame.

## Control Flow

- Initialization populates condition records for peer wrap, duplicate address, MAC frame/not-copied conditions, neighbor/path changes, port LER/EB errors, and port connection/path events.
- When an event arrives, `smt_srf_event` locates the EVC, updates condition or multiple-event flags, sets the SMT transition timestamp, and marks reports pending.
- The SRF state machine enforces a two-second holdoff after recent assertions/deassertions/events, exponentially backs off repeat reports up to 32 seconds, and enters disabled state when `fddiSMTStatRptPolicy` is false.
- Sending an SRF builds a multicast frame, adds station status parameters, appends parameters for all records with `evc_rep_required`, sends via `smt_send_frame`, and clears reported events while preserving still-asserted conditions.

## Dependencies

- SMT/FDDI structures and constants from `h/types.h`, `h/fddi.h`, `h/smc.h`, `h/smt_p.h`, and `h/smtstate.h`.
- SMT frame construction helpers from `smt.c`, including `smt_build_frame`, `smt_add_para`, `smt_send_frame`, and `smt_set_timestamp`.
- Ring-status and debug helpers such as `RS_SET`, `SMT_PANIC`, and optional `snmp_srf_event`.
- MIB flags and counters initialized in `smtdef.c` and updated by SMT/PCM/RMT code.

## Integration Points

- `smtinit.c` calls `smt_init_evc` during full SMT initialization.
- `smt.c` calls `smt_srf_event` periodically and when MAC/neighbor/error conditions change.
- Other state machines report port, path, wrap, duplicate-address, LER, and EB-error changes through this entry point.
- Generated SRF frames leave through the normal SMT transmit path and depend on MAC availability (`smc->r.sm_ma_avail`).

## Risks

- EVC table size must match `smc->evcs`; the code panics if initialization overflows but silent semantic mistakes remain possible if event ordering changes.
- Conditions and events use different pointer fields; a wrong binding can leave a report flag stuck or update the wrong MIB object.
- Holdoff and exponential threshold logic affects network-visible management traffic; errors can flood SRFs or suppress important alarms.
- SRF is compiled out for `SLIM_SMT` or `BOOT`, so callers must be compatible with configurations where this implementation is absent.

## Test/Build Signals

- Build signal: full SMT builds must resolve all SRF parameter IDs and MIB fields used in `evc_inits`.
- Runtime signal: asserting/deasserting duplicate-address, MAC error, not-copied, LER, and port events should produce SRFs after the expected holdoff.
- Policy signal: toggling `fddiSMTStatRptPolicy` should move between disabled and wait states and clear pending reports when reenabled.
- Failure signal: missing SRF multicast frames, repeated reports for cleared events, or stale MIB condition flags point at EVC binding or clear/report logic.
