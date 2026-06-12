# Research: sources/linux/tools/testing/selftests/net/forwarding/tc_taprio.sh

## Purpose
This selftest validates TAPRIO time-aware scheduling with hardware offload. It checks gate-open/gate-closed behavior, PTP synchronization interaction, max SDU enforcement, and behavior across clock jumps.

## Important APIs/Data Structures
`ALL_TESTS` includes clock-jump and TAPRIO/PTP/max-SDU cases. Key constants include stream VLAN/priority values, `CYCLE_TIME_NS`, `GATE_DURATION_NS`, `FUDGE_FACTOR`, and `SHIFT_TIME_NS`. Important helpers are `ptp_setup`, `txtime_setup`, `taprio_replace`, `probe_path_delay`, `run_test`, subtest wrappers, and `test_max_sdu`.

## Control Flow
Setup creates a VLAN-filtering bridge between H1/H2, configures ETF/TXTIME on H1, starts PTP temporarily to measure path delay, then stops PTP. Tests later start PTP as needed, install TAPRIO schedules on switch ports, run isochron traffic at controlled base times/priorities, analyze received timestamps with small Python postprocessing scripts, and validate delay or drop expectations.

## Dependencies
It sources `tc_common.sh`, `lib.sh`, and `tsn_lib.sh`, and requires `python3`, `tc` TAPRIO/MQPRIO/ETF support, `ptp4l`, `phc2sys`, `isochron`, numpy in the generated postprocess script, VLAN bridge support, and offload capability.

## Integration Points
The file integrates PTP time synchronization, SO_TXTIME/ETF transmit scheduling, TAPRIO gate control, bridge forwarding, and isochron measurement. It is a high-level TSN pipeline test rather than a simple classifier test.

## Risks
Timing sensitivity is high: PHC synchronization, path delay, CPU scheduling, and clock jumps can all affect results. Generated temporary Python files and isochron data must be cleaned. The test assumes H1/H2 share a PHC relationship and skips or fails depending on offload availability.

## Test/Build Signals
Signals include offload gating, ping checks, isochron receive counts, median delay comparisons, max-SDU pass/fail checks, and `log_test` output. There is no build stage, but runtime prerequisites are substantial.
