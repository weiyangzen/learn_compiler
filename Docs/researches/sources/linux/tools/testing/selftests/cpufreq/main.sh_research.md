# Research: sources/linux/tools/testing/selftests/cpufreq/main.sh

## Purpose
Acts as the cpufreq kselftest entry point, selecting a test mode and emitting KTAP output.

## Important APIs/Data Structures
Sources all helper scripts plus ../kselftest/ktap_helpers.sh, parses -t/-o/-d/-g, defines prerequisite(), do_test(), clear_dumps(), and dmesg_dumps().

## Control Flow
main.sh prints a KTAP header and one-test plan, validates root/sysfs/cpufreq prerequisites, clears output files, runs the requested function through tee, captures dmesg summaries, and reports a single pass on completion.

## Dependencies
Requires root, sysfs, cpufreq sysfs, taskset, dmesg, helper scripts staged in the same directory, and optional module filenames for modtest.

## Integration Points
The cpufreq Makefile registers this as TEST_PROGS, making it the suite's externally invoked command.

## Risks
Some test modes are disruptive: suspend/hibernate, CPU hotplug, governor races, and module load/unload. Output files are written in the current directory using OUTFILE.

## Test/Build Signals
KTAP output has plan 1 and Completed successfully on pass; skips use KSFT_SKIP and fatal setup errors use ktap_exit_fail_msg.
