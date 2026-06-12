# Research: sources/linux/drivers/net/fddi/skfp/smt.c

## Purpose

This file implements the FDDI Station Management (SMT) frame engine. It initializes station identity, runs the periodic SMT task, receives and validates SMT frames, sends NIF/ECF/SIF/RDF responses, fills SMT parameters from the MIB, swaps protocol byte order, and executes selected parameter-management actions.

## Important APIs/Data Structures

- Public entry points include `smt_agent_init`, `smt_agent_task`, `smt_event`, `smt_received_pack`, `smt_send_frame`, `smt_build_frame`, `smt_check_para`, `sm_to_para`, `smt_swap_para`, and `smt_action`.
- `struct smt_header` is the common protocol header; many `struct smt_p_*` parameter structures are populated by `smt_fill_*` helpers.
- `SMbuf` carries SMT frames between the SMT layer and the driver/hardware path.
- `smc->sm` stores SMT timers, pending transaction IDs, neighbor timers, reconnect countdowns, and cached timestamps.
- `smt_pdef[]` maps SMT parameter IDs to expected lengths and byte-swap format strings.

## Control Flow

- `smt_agent_init` records the local SMT address, builds the station ID from the built-in address, clears neighbor state, resets pending transaction IDs, and prepares counters.
- `smt_agent_task` arms the recurring SMT timer; `smt_event` runs once per second for watchdog polling, LEM/MAC condition evaluation, SRF checks, NIF announcements, neighbor expiration, and token-count emulation.
- `smt_received_pack` filters by frame control, destination, NSA/A-indicator, frame length, and SMT version, then dispatches by SMT class and request/reply type.
- Response helpers build protocol frames with `smt_build_frame`, fill parameter blocks, assign destination and transaction ID, and call `smt_send_frame`.
- `smt_send_frame` sets source/station identity, swaps header and parameter fields for transmission, converts canonical MAC bytes when needed, updates counters, and hands the frame to `smt_send_mbuf`.
- `smt_swap_para` walks variable-length parameter blocks and applies per-parameter byte swaps on little-endian builds.

## Dependencies

- Shared FDDI/SMT definitions from `h/types.h`, `h/fddi.h`, `h/smc.h`, and `h/smt_p.h`.
- Driver callbacks such as `driver_get_bia`, `smt_send_mbuf`, `smt_get_mbuf`, `smt_free_mbuf`, and hardware canonical-address conversion.
- State-machine and management modules for ECM, RMT, PCM, CFM, ESS/SBA, PMF, MIB counters, LEM evaluation, and SRF reporting.
- Kernel helpers/macros including `bitrev8`, byte swapping, `struct_size`, and address predicates.

## Integration Points

- `smtinit.c` calls this file's initialization and task setup during interface open.
- `skfddi.c` receives SMT/NSA/local frames from hardware and sends them through this frame engine; `smt_send_frame` returns generated frames to the hardware path.
- `srf.c` depends on `smt_build_frame`, `smt_add_para`, `smt_send_frame`, and timestamp helpers to build SRF messages.
- MIB defaults from `smtdef.c` are read and updated when filling SIF/NIF parameters or evaluating error conditions.
- PMF actions in `smt_action` queue events into ECM/PCM/CFM/RMT state machines.

## Risks

- SMT frames contain variable-length parameters; incorrect length validation or swap-format metadata can overrun or misparse a frame.
- Transaction ID and pending-reply state drive NIF/ECF neighbor discovery; stale pending slots can suppress later requests.
- The code mixes local frames, canonical/noncanonical FDDI addresses, and byte-swapped headers, so address conversion order is important.
- Periodic event processing touches many counters and state machines; a slow or missed timer can delay SRF reports, neighbor expiry, and watchdog service.
- Some behavior is compile-time conditional (`SLIM_SMT`, `ESS`, `SBA`, `LITTLE_ENDIAN`, debug options), so test coverage can differ substantially by build configuration.

## Test/Build Signals

- Build signal: all SMT parameter structures and `SWAP_*` format macros must match the protocol layouts or `smt_swap_para` will fail to compile or behave incorrectly.
- Runtime signal: periodic NIF announcements, SIF config/operation replies, ECF echo handling, RDF generation for malformed requests, and SRF-triggered state changes exercise this file.
- Diagnostic signal: SMT debug output shows received frame classes, version failures, RDF reasons, and sent frame types when enabled.
- Failure signal: missing neighbor updates, repeated RDF length/version errors, stuck duplicate-address flags, or absent SMT transmit/copy counters indicate problems in receive validation or periodic processing.
