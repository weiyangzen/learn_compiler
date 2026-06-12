# Research: sources/linux/drivers/net/fddi/skfp/pmf.c

## Purpose

`pmf.c` processes SMT 7.2 Parameter Management Frames. It handles PMF GET and SET requests, authorizes remote changes, validates set counts, builds reply frames, reads and writes FDDI MIB fields through a parameter table, performs byte-order conversion, and triggers side effects when settable parameters affect MAC, path, port, RMT, ECM, ESS, or SBA behavior.

The implementation is compiled only when `SLIM_SMT` is not defined.

## Important APIs/Data Structures

The central table is `p_tab[]`, an array of `struct s_p_tab`:

- `p_num` is the SMT parameter code.
- `p_access` is one of `AC_G`, `AC_GR`, `AC_S`, `AC_NA`, or `AC_GROUP`.
- `p_offset` is an offset into a MIB structure.
- `p_swap` is a compact format string describing how to marshal/unmarshal the value.

Important public functions are:

- `smt_pmf_received_pack()` receives a PMF frame from SMT receive handling and sends a reply for GET/SET classes.
- `smt_add_para()` appends one parameter to a reply, including indexed MAC/path/port parameters and special condition parameters.

Important static helpers are:

- `smt_build_pmf_response()` constructs the reply frame and processes all request parameters.
- `smt_authorize()` checks optional station ID and password authorization.
- `smt_check_set_count()` checks optimistic concurrency through `SMT_P1035`.
- `smt_set_para()` validates and applies SET parameters.
- `smt_get_ptab()`, `smt_mib_phys()`, and `port_to_mib()` resolve table entries and SAS/DAS port indexing.

## Control Flow

`smt_pmf_received_pack()` converts the `SMbuf` into an SMT header, starts the watchdog, and only handles `SMT_PMF_GET` and `SMT_PMF_SET`. It calls `smt_build_pmf_response()` and sends the returned mbuf with `smt_send_frame()`.

`smt_build_pmf_response()` allocates an SMT mbuf, mirrors the request destination/class/TID into a reply, reserves space for reason, timestamp, set count, and last-set station ID, then iterates the request parameters. It validates parameter lengths and alignment, expands group requests into all table entries in that group, handles indexed MAC/path/port ranges, calls `smt_set_para()` for SET requests, and calls `smt_add_para()` to echo or return current values. On a successful SET, it increments the set count, updates the set-count timestamp, stores the request station ID, and rewrites the set-count/last-set parameters in the reply.

`smt_add_para()` resolves the correct MIB base, enforces local-only private parameters, refreshes live counters or line state for special parameters, builds special condition payloads when needed, and otherwise copies values according to the table's swap string.

`smt_set_para()` parses incoming values, validates access and range constraints, then applies updates and side effects. Examples include queuing `RM_ENABLE_FLAG` for `fddiMACMA_UnitdataEnable`, calling `rtm_set_timer()` for path T_Rmode, recalculating MAC operational values and queuing ECM disconnect on path timing changes, and dispatching station/port actions through `smt_action()`.

## Dependencies

The file includes `h/types.h`, `h/fddi.h`, `h/smc.h`, `h/smt_p.h`, and `h/smtstate.h`. It relies on FDDI MIB structure layouts, SMT parameter structure definitions, and parameter IDs from those headers.

External dependencies include `smt_get_mbuf()`, `smt_send_frame()`, `smt_start_watchdog()`, `smt_set_timestamp()`, `sm_to_para()`, `mac_update_counter()`, `sm_pm_get_ls()`, `cem_build_path()`, `smt_set_mac_opvalues()`, `queue_event()`, `rtm_set_timer()`, `smt_action()`, and optional ESS/SBA helpers.

## Integration Points

PMF integrates with receive handling in `hwmtm.c` and SMT frame dispatch outside this work item. The MIB values it reads and writes are maintained by PCM, RMT, MAC, CFM, ECM, ESS, and SBA modules.

Important event integration points include:

- `EVENT_RMT` with `RM_ENABLE_FLAG` when MAC unitdata enable changes.
- `EVENT_ECM` with `EC_DISCONNECT` when MAC/path operational values require reconnect.
- Station and port actions through `smt_action()`.

Port index mapping is tied to SAS/DAS behavior: SAS exposes only one MIB-visible PHY through `port_to_mib()`.

## Risks

The compact swap-string marshalling is powerful but fragile. A wrong format character or MIB offset can corrupt reply payloads or write the wrong field. Length and alignment checks are therefore central to safety.

SET handling has side effects beyond assigning MIB values. Missing a side effect can leave hardware and MIB state inconsistent; applying one too eagerly can disconnect the ring unnecessarily.

Authorization is optional: all-zero configured station/password fields disable the respective checks. This is intentional but security-sensitive for remote PMF SET behavior.

The file directly casts reply buffer positions to parameter-specific structures. Buffer length accounting through `pcon.pc_len` must remain correct to avoid overruns.

## Test/Build Signals

Build signals include successful compilation when `SLIM_SMT` is unset and optional `ESS`, `SBA`, `FDDI_MIB`, and debug flags vary.

Runtime tests should include PMF GET for station, MAC, path, and port groups; indexed GET with index zero expansion; malformed length/alignment requests; unauthorized SET; stale set-count SET; range validation failures; successful local-only private parameter changes; and side-effect validation for RMT enable, path timers, station actions, and port actions.
