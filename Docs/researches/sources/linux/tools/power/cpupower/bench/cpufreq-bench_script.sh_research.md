# Research: sources/linux/tools/power/cpupower/bench/cpufreq-bench_script.sh

## Purpose

`cpufreq-bench_script.sh` automates a matrix of ondemand governor `up_threshold` and `sampling_rate` settings, then plots the resulting benchmark logs.

## Important APIs and Data Structures

The script defines `UP_THRESHOLD`, `SAMPLING_RATE`, `measure()`, and `create_plots()`. It writes sysfs tunables under `/sys/devices/system/cpu/cpu0/cpufreq/ondemand/` and calls `cpufreq-bench` plus `cpufreq-bench_plot.sh`.

## Control Flow

`measure()` loops over all threshold/rate combinations, writes requested values, reads them back for verification, and runs `cpufreq-bench` into combination-specific log directories. `create_plots()` builds comparison commands for each threshold, each sampling rate, and the full matrix.

## Dependencies

It depends on bash, writable ondemand governor sysfs tunables, installed bench/plot tools, and `/var/log/cpufreq-bench` output paths.

## Integration Points

It is installed as benchmark documentation/support material for repeatable ondemand tuning experiments.

## Risks

It assumes CPU0 and the legacy ondemand sysfs layout. It uses `eval` to execute constructed plot commands, so log path/title construction must remain controlled.

## Test and Build Signals

Signals include sysfs write/read verification messages, created per-parameter log directories, and generated comparison plots.
