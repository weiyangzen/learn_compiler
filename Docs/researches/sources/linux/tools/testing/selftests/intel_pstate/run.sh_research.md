# Research: sources/linux/tools/testing/selftests/intel_pstate/run.sh

## Purpose

`run.sh` is the Intel P-state selftest driver. It steps the maximum CPU frequency from the reported maximum down to the minimum in 100 MHz increments, runs CPU load on every processor, captures observed frequencies and MSR state, and prints a summary table comparing requested and actual behavior.

## Important APIs and Data Structures

- `EVALUATE_ONLY` can skip active frequency changes and re-evaluate existing `/tmp/result.*` files.
- `ksft_skip=4` is the kselftest skip status.
- `run_test(file_ext)` launches `./aperf <cpu>` on all CPUs, samples `/proc/cpuinfo`, appends `./msr 0`, records `intel_pstate/max_perf_pct`, and waits for all background load jobs.
- `mkt_freq`, `min_freq`, and `max_freq` are derived from `/proc/cpuinfo` and `cpupower frequency-info -l`.
- Result files under `/tmp/result.<freq>`, `/tmp/result.freqs`, and `/tmp/result.tab` carry intermediate and final table data.

## Control Flow

The script skips on non-x86 systems, non-root active runs, or missing `cpupower`. It computes CPU count and frequency range, then, unless evaluating only, loops from maximum to minimum frequency in 100 MHz steps. For each target it sets the powersave governor maximum via `cpupower frequency-set`, runs load and samples state, then restores the maximum frequency at the end. Finally it prints CPU frequency metadata and formats a five-column table with target, actual, difference, MSR value, and scaled max performance percentage.

## Dependencies

The script depends on x86 hardware using the `intel_pstate` driver, root privileges for active frequency changes, `cpupower`, `/proc/cpuinfo`, `/sys/devices/system/cpu/intel_pstate/max_perf_pct`, `nproc`, shell job control, and local `aperf` and `msr` helper binaries.

## Integration Points

The Intel P-state Makefile registers this script as `TEST_PROGS` and builds its helper binaries on x86. The script directly exercises sysfs P-state controls and uses MSR readings to correlate requested frequency limits with processor control state.

## Risks

The test mutates system CPU frequency policy and assumes it can restore the maximum at the end. Frequency sampling from `/proc/cpuinfo` may produce multiple values; the script intentionally records or filters them but notes that repeated values may require manual result-file review. Parsing the marketing frequency from the CPU model name is heuristic. The script exits `0` after printing the table and does not enforce numerical pass/fail thresholds itself.

## Test/Build Signals

Skip signals are explicit messages for non-x86, non-root active execution, or missing `cpupower`. Runtime progress prints target frequency changes, per-CPU `aperf` launches, job waits, and the final frequency comparison table. Helper failures or missing `/tmp/result.<freq>` data will generally surface as shell errors or malformed table fields.
