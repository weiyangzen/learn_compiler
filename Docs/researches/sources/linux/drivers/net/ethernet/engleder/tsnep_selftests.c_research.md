# Research: sources/linux/drivers/net/ethernet/engleder/tsnep_selftests.c

## Purpose
`tsnep_selftests.c` provides offline ethtool self-tests for TSNEP gate control and taprio offload behavior. It validates enable timeout handling, normal TAPRIO schedules, schedule changes, and cycle-time extension cases against hardware state registers.

## Important APIs/Data Structures
- `enum tsnep_test` names four tests: enable timeout, TAPRIO, TAPRIO change, and TAPRIO extension.
- `tsnep_ethtool_get_test_count()`, `tsnep_ethtool_get_test_strings()`, and `tsnep_ethtool_self_test()` are exported to TSNEP ethtool support.
- Test helpers build `struct tc_taprio_qopt_offload` objects and call `tsnep_tc_setup()`.
- Gate validation reads `TSNEP_GC`, `TSNEP_GC_TIME`, and system-time registers, then compares them with `adapter->gcl` software state.

## Control Flow
Self-test execution only runs when ethtool requests offline tests; online mode reports all tests as skipped/successful. The enable test writes minimal gate-control lists to A and B, enables timeout windows with varying delays, and verifies whether hardware blocks late enables. TAPRIO tests allocate flexible offload structures, program schedules, optionally delay base times into the future, call the TC setup path, poll gate state for a fixed duration, and disable taprio between scenarios. Failures set `ETH_TEST_FL_FAILED` and mark the corresponding result nonzero.

## Dependencies
- TSNEP gate-control register definitions and `adapter->gcl` state from the TC implementation.
- `tsnep_get_system_time()` from the PTP file.
- Linux ethtool self-test ABI and TAPRIO offload structures from packet scheduler headers.

## Integration Points
- The TSNEP ethtool operations file surfaces these names and results to userspace.
- The tests drive `tsnep_tc_setup()` instead of bypassing the TC path for most schedule validation.
- They exercise the same gate-control lock and state machine used by production taprio offload.

## Risks
- Tests are hardware timing-sensitive and use nanosecond delays, system-time snapshots, and short polling windows.
- They directly read and write gate-control registers, so they must remain offline-only.
- The expected state model mirrors `tsnep_tc.c`; bugs shared by both model and implementation may escape detection.
- Allocation failures in flexible TAPRIO test objects cause test failure.

## Test/Build Signals
- Run with `ethtool -t <dev> offline` on hardware with gate-control support.
- Expected test names are exactly the four strings in `tsnep_test_strings`.
- A passing run leaves gate control disabled after each TAPRIO scenario; failed runs set the ethtool failed flag and nonzero per-test result.
