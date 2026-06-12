# Research: sources/linux/drivers/net/ethernet/engleder/tsnep_tc.c

## Purpose
`tsnep_tc.c` implements TC taprio hardware offload for TSNEP gate control. It validates schedules, writes gate-control lists, computes safe start/change times, switches between hardware GCL banks, reports taprio capabilities, and disables gate control during cleanup.

## Important APIs/Data Structures
- `tsnep_tc_setup()` handles `TC_QUERY_CAPS` and `TC_SETUP_QDISC_TAPRIO`.
- `struct tsnep_gcl` stores base time, cycle time, extension, start/change state, operation array, and mapped GCL bank address.
- `tsnep_validate_gcl()` enforces supported taprio commands, gate masks, interval minimums, cycle-time sums, entry count, and extension bounds.
- `tsnep_write_gcl()`, `tsnep_enable_gcl()`, `tsnep_cut_gcl()`, and `tsnep_extend_gcl()` implement hardware list programming and live schedule transition logic.
- `adapter->gate_control_lock`, `gate_control_active`, and `next_gcl` coordinate bank switching.

## Control Flow
TC setup rejects unsupported hardware or commands, handles destroy by disabling gate control, and handles replace by validating the offload request. Replacement writes the next inactive GCL bank, selects the current bank if one is active, starts a hardware timeout, computes a start time safely after the timeout and any required transition duration, writes either a start time or change time, enables bank A or B, and retries if hardware reports a timeout. After a successful enable it marks gate control active and flips the next bank index.

## Dependencies
- TSNEP PTP time reads via `tsnep_get_system_time()`.
- Linux TC taprio offload structures and capability query types.
- TSNEP gate-control and GCL hardware registers.
- Probe-time feature detection in `tsnep_main.c` sets `adapter->gate_control`.

## Integration Points
- `tsnep_main.c` exposes this through `ndo_setup_tc`, calls `tsnep_tc_init()` during probe, and `tsnep_tc_cleanup()` during remove.
- `tsnep_selftests.c` drives this path for offline gate-control validation.
- The TC capability query advertises per-TXQ gate masks when gate-control hardware exists.

## Risks
- Start/change timing is constrained by a 32-bit gate-control time register and requires near-future scheduling.
- Live GCL changes may require inserted operations, cycle cuts, or extensions; off-by-one timing bugs can open wrong gates.
- Timeout retry logic must clean inserted operations from the current GCL before retrying.
- Unsupported commands, masks, too many entries, and too-small intervals must remain rejected to protect hardware assumptions.

## Test/Build Signals
- Build requires packet scheduler TC taprio interfaces.
- Runtime checks include `tc qdisc replace ... taprio ... flags 0x2` for offload, `tc qdisc del`, capability queries, and the TSNEP offline self-tests.
- Hardware without gate control should return `-EOPNOTSUPP` for taprio offload and capability queries.
