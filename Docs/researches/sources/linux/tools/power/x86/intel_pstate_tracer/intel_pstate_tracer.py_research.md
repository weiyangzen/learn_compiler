# Research: sources/linux/tools/power/x86/intel_pstate_tracer/intel_pstate_tracer.py

## Purpose

`intel_pstate_tracer.py` collects or parses `power:pstate_sample` trace events for the `intel_pstate` driver, converts samples into CSV files, and generates per-CPU and all-CPU PNG plots through gnuplot. It can either read an existing trace file or enable tracing for a requested interval and then process the captured data.

## Important APIs and Data Structures

- Column constants such as `C_CPU`, `C_TO`, `C_FREQ`, `C_LOAD`, and `C_ELAPSED` define CSV column positions for plotting.
- Global arrays `last_sec_cpu` and `last_usec_cpu` track previous timestamps per CPU, with `MAX_CPUS` fixed at 256.
- `cpu_mask` is a NumPy array controlling which CPUs are accepted.
- `read_trace_data()` parses trace lines with regular expressions and computes elapsed time, duration, load, frequency, and TSC GHz.
- `store_csv()` writes the aggregate `cpu.csv`.
- `split_csv()` creates `cpuNNN.csv` files from the aggregate file.
- Plot functions use `Gnuplot.Gnuplot` to generate PNG charts for p-states, busy metrics, load, frequency, durations, scaled busy, IO boost, and TSC GHz.
- Trace-control helpers write to `/sys/kernel/tracing/trace`, `/sys/kernel/tracing/buffer_size_kb`, and the pstate_sample enable file.

## Control Flow

The script parses options in `__main__`. It requires either `--trace_file` or `--interval` plus `--name`. If no CPU list is supplied, all 256 possible CPU slots are enabled in `cpu_mask`.

It creates `results/<testname>`, initializes `cpu.csv`, and either reads the supplied trace file or enables tracing, sleeps for the requested interval, and disables tracing. `read_trace_data()` scans each trace line, extracts pstate sample fields, skips the first sample per CPU because duration needs a previous timestamp, appends computed rows to `cpu.csv`, tracks the highest CPU seen, and splits the aggregate CSV into per-CPU files. If graph data exists, it generates per-CPU plots for every CPU from zero through `current_max_cpu`, then all-CPU summary plots, fixes ownership for sudo-created files, and returns to the original tree.

`signal_handler()` disables tracing and frees the trace buffer on SIGINT during interval mode.

## Dependencies

Runtime dependencies include Python 3.6+, `Gnuplot`, NumPy, gnuplot, Linux tracing mounted at `/sys/kernel/tracing`, the `power/pstate_sample` trace event, and shell utilities used by `subprocess`/`os.system` (`ls`, `sed`, `grep`). Interval capture normally requires root.

## Integration Points

The script is a standalone diagnostic tool under `tools/power/x86`. It integrates with the kernel tracing subsystem and the `intel_pstate` trace event format. Output artifacts are written under a local `results` directory and are intended for performance debugging rather than for the Intel Speed Select C code path.

## Risks

- The regular expression is tightly coupled to trace line formatting and may fail if field order or names change.
- `MAX_CPUS` is fixed at 256; larger systems abort or silently ignore higher CPU IDs depending on path.
- `split_csv()` and all-CPU plot functions shell out with pattern commands; unusual filenames or missing files can produce shell-level failures.
- Existing result directories are refused, so reruns require a new test name.
- The first sample per CPU is intentionally skipped for computed metrics.
- Trace buffer writes and event enable/disable need permissions and can affect active tracing sessions.
- Broad `except` blocks hide specific IO and parsing errors.

## Test and Build Signals

There is no build step. Basic validation is `python3 intel_pstate_tracer.py -h`, parsing a known trace file with `-t`, creating a short interval capture as root, verifying `results/<name>/cpu.csv` and `cpuNNN.csv` files, and checking PNG generation. Dependency failures surface as import errors for `Gnuplot`/NumPy or runtime errors from missing tracing files.
