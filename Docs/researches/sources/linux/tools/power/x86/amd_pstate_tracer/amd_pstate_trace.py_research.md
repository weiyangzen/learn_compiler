# Research: sources/linux/tools/power/x86/amd_pstate_tracer/amd_pstate_trace.py

## Purpose

`amd_pstate_trace.py` is a Python tracing and plotting utility for AMD P-State driver performance. It reads AMD CPU trace events either from an existing trace file or from a timed live trace capture, extracts per-CPU P-State telemetry, writes CSV data, splits the CSV into per-CPU files through the shared Intel pstate tracer helper module, and produces gnuplot PNG graphs for frequency, desired performance, and CPU load.

The script is designed as a close AMD-specific adaptation of the existing `intel_pstate_tracer` workflow. Its output is organized under `results/<test_name>/`.

## Important APIs and Data Structures

The file defines CSV column index constants such as `C_CPU`, `C_USEC`, `C_MIN_PERF`, `C_DES_PERF`, `C_MAX_PERF`, `C_FREQ`, `C_LOAD`, `C_SAMPLE`, and `C_ELAPSED`. These constants are used in gnuplot expressions so graph definitions remain aligned with the generated CSV layout.

Global state includes `MAX_CPUS`, `sample_num`, `last_sec_cpu`, `last_usec_cpu`, `start_time`, `test_name`, `trace_file`, `graph_data_present`, `current_max_cpu`, and `cpu_mask`. The `last_*_cpu` arrays track the previous timestamp per CPU so the parser can compute sample duration. `cpu_mask` controls which CPUs are emitted to CSV and graphed.

`plot_per_cpu_freq()`, `plot_per_cpu_des_perf()`, and `plot_per_cpu_load()` each generate a per-CPU PNG from `cpuNNN.csv`. `plot_all_cpu_frequency()`, `plot_all_cpu_des_perf()`, and `plot_all_cpu_load()` generate aggregate plots over all `cpu???.csv` files.

`cleanup_data_files()` initializes `cpu.csv` with its header. `store_csv()` appends one parsed sample row to `cpu.csv` when the CPU is enabled in `cpu_mask`. `read_trace_data()` parses raw trace lines, computes elapsed time, sample duration, load, and GHz frequency, and then calls `ipt.split_csv()` to produce per-CPU CSV files.

`signal_handler()` disables tracing and frees buffers on `SIGINT` when the script is running a live timed interval.

## Control Flow

At import/runtime startup, the script imports `intel_pstate_tracer` from the sibling `../intel_pstate_tracer` directory and installs the `SIGINT` handler. It parses options with `getopt`:

`-t` or `--trace_file` selects an existing trace file relative to the script directory. `-i` or `--interval` enables a live trace capture for the specified number of seconds. `-c` selects comma-separated CPUs. `-n` supplies the required test name. `-m` sets trace buffer memory size.

The script requires a trace source option and a test name. It initializes `cpu_mask` to the requested CPUs or all CPUs, creates `results/<test_name>`, changes into that directory, prints the Python version, and initializes `cpu.csv`.

For interval mode, it switches the input file to `/sys/kernel/tracing/trace`, clears the trace, sets the trace buffer size, enables `/sys/kernel/tracing/events/amd_cpu/enable`, sleeps for the requested interval, and disables tracing. For file mode, it reads the requested trace file directly.

`read_trace_data()` walks each trace line and matches AMD P-State fields: CPU number, timestamp seconds and microseconds, `amd_min_perf`, `amd_des_perf`, `amd_max_perf`, `freq`, `mperf`, `aperf`, and `tsc`. The first matching sample establishes `start_time`; later samples per CPU compute `duration_ms`, `elapsed_time`, `load = mperf * 100 / tsc`, and `freq_ghz = freq / 1000000`. Valid rows are written to `cpu.csv`, then split into CPU-specific files.

After parsing, interval mode clears and frees tracing buffers. If no valid graph data was seen, the script exits with status 2. Otherwise it emits all per-CPU and aggregate graphs, fixes file ownership through the helper module, and returns to the directory two levels above `results/<test_name>`.

## Dependencies

The script uses Python standard modules `datetime`, `subprocess`, `os`, `time`, `re`, `signal`, `sys`, `getopt`, and `decimal`, plus third-party `Gnuplot` and `numpy`.

It depends on the sibling `intel_pstate_tracer` Python module for shared helpers: `print_help()`, `common_gnuplot_settings()`, `set_4_plot_linestyles()`, `split_csv()`, trace control functions, buffer control functions, and ownership fixing.

Runtime system dependencies include gnuplot, gnuplot Python bindings, NumPy, tracefs mounted at `/sys/kernel/tracing`, and the AMD CPU trace event enable file `/sys/kernel/tracing/events/amd_cpu/enable`.

## Integration Points

The main integration point is Linux ftrace/tracefs. In live mode, the script controls trace capture by clearing `/sys/kernel/tracing/trace`, changing buffer size, enabling the AMD CPU event, and later disabling and freeing the buffer.

The second integration point is the shared Intel pstate tracer infrastructure. This AMD script reuses plot styling, CSV splitting, help output, ownership repair, and trace setup/teardown helpers from `intel_pstate_tracer`.

Output integration is file based. `cpu.csv` is the master data set; `ipt.split_csv()` creates `cpuNNN.csv` files; gnuplot writes PNGs such as `cpu000_frequency.png`, `cpu000_des_perf.png`, `cpu000_load.png`, `all_cpu_frequencies.png`, `all_cpu_des_perf.png`, and `all_cpu_load.png`.

## Risks

The parser uses one large regular expression tightly coupled to the exact AMD trace event text. Tracepoint format changes, missing fields, wider CPU formatting, or unexpected task names can silently skip data and lead to `No valid data to plot`.

CPU indexes are only guarded when building `cpu_mask`; parsed trace CPU indexes are used to index fixed-size arrays. A trace line with a CPU number greater than or equal to `MAX_CPUS` would risk an index error.

`load = mperf * 100 / tsc` assumes `tsc` is nonzero. Malformed or unusual trace data with `tsc=0` would raise a decimal division error.

The aggregate plot functions use shell commands with `shell=True` to list `cpu???.csv`; this is low risk in the controlled output directory but still depends on shell availability and matching file names. The test name directory must be unique because reruns into the same name are refused.

Live tracing requires privileges and mutates global ftrace state. The `SIGINT` handler performs cleanup only when `interval` is set; unexpected termination may leave buffers or event state configured until manually reset.

## Test and Build Signals

There is no compile step. Syntax can be checked with `python3 -m py_compile sources/linux/tools/power/x86/amd_pstate_tracer/amd_pstate_trace.py`, assuming dependencies are importable or import errors are acceptable for runtime-only validation.

A file-mode smoke test needs a representative AMD trace file and can run with `-t <file> -n <unique_name>`. A live test needs root, tracefs, the AMD P-State event, and gnuplot dependencies, and can run with `-i <seconds> -n <unique_name>`.

Successful validation signals are creation of `results/<test_name>/cpu.csv`, per-CPU CSVs, per-CPU PNGs, and aggregate PNGs. Failure signals include missing Python packages, missing tracefs event files, no matching trace lines, or an existing `results/<test_name>` directory.
