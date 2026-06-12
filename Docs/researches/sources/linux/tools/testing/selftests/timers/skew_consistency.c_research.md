# Research: sources/linux/tools/testing/selftests/timers/skew_consistency.c

## Purpose
This meta-test stresses clock consistency while rapidly changing the kernel frequency adjustment through `ADJ_FREQUENCY`.

## Important APIs and Data Structures
It uses `struct timex tx`, forks a child that runs `./inconsistency-check -t 60`, and alternates `tx.freq` between plus and minus 500 ppm encoded as `ppm << 16`.

## Control Flow
`main()` forks the consistency checker, then loops until the child exits, flipping the frequency every 500 ms with `adjtimex()`. After the child completes it attempts to reset the frequency state and reports pass or fail based on the child status.

## Dependencies
It depends on `fork`, `waitpid(WNOHANG)`, `adjtimex`, `usleep`, the local `inconsistency-check` executable, and kselftest exits.

## Integration Points
It integrates with timers selftests as an orchestrator that drives time-discipline changes while another test checks observed clock monotonicity and consistency.

## Risks
It mutates global clock frequency and may conflict with NTP or other time daemons. The reset path sets `modes = ADJ_FREQUENCY` but assigns `offset = 0`, so the intended frequency reset depends on struct state. Missing dependent executable fails the child.

## Test/Build Signals
Success prints `[OK]` when the child returns zero. Nonzero child status prints `[FAILED]` and exits fail.
