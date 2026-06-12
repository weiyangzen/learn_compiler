# Research: sources/linux/tools/power/cpupower/bench/cpufreq-bench_plot.sh

## Purpose

`cpufreq-bench_plot.sh` converts one or more cpufreq-bench log files into a gnuplot-generated performance graph.

## Important APIs and Data Structures

It uses shell arrays `file[]` and `title[]`, options `-o`, `-t`, and `-p`, a temporary directory, and generated `plot_script.gpl` plus per-log data files.

## Control Flow

The script parses plot options, then consumes positional pairs of `logfile` and title. For each log it checks existence, warns if load and sleep columns differ, extracts milliseconds and percentage columns with `awk`, writes a gnuplot command joining all datasets, runs `gnuplot`, and removes the temporary directory.

## Dependencies

It depends on bash, `mktemp`, `grep`, `awk`, `gnuplot`, and the cpufreq-bench log column format.

## Integration Points

It is installed with the bench tool to visualize benchmark runs produced by `cpufreq-bench` or the provided benchmark script.

## Risks

Arguments are interpolated into shell and gnuplot contexts with limited quoting. The `-o` option appends the current picture type at parse time, so option order with `-p` can affect the filename extension.

## Test and Build Signals

Signals include generated image files for one and multiple logs, warnings for unequal load/sleep columns, and cleanup of the temporary directory after gnuplot exits.
