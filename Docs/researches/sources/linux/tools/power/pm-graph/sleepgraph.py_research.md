# Research: sources/linux/tools/power/pm-graph/sleepgraph.py

## Purpose

`sleepgraph.py` is a standalone Linux power-management analysis tool for measuring suspend, resume, hibernate, and command execution timelines. It can execute a live suspend/resume test, collect `dmesg` and ftrace output, parse either modern trace events or legacy kernel log messages, and render an interactive HTML report that highlights phase timing, device callbacks, callgraphs, firmware timing, process activity, and common kernel error signatures.

The script also supports utility modes for reporting suspend modes, system information, ACPI FPDT firmware records, ftrace function lists, device runtime PM state, Wi-Fi resume status, and aggregate summaries from prior HTML reports.

## Important APIs and Data Structures

The central configuration object is `SystemValues`. It is instantiated globally as `sysvals` and holds runtime options, sysfs/debugfs paths, trace event names, suspend mode state, output file names, ftrace/kprobe settings, firmware paths, HTML flags, and helper methods for environment checks, ftrace setup, log writing, system metadata, Wi-Fi polling, runtime suspend toggling, and command-line result output.

`Data` is the main per-test model. It stores absolute timing markers such as `start`, `end`, `tSuspended`, `tResumed`, `tKernSus`, and `tKernRes`; phase dictionaries under `dmesg`; device callback/action records; process-timeline samples; device properties; firmware values; error summaries; and helper routines for setting phases, adding actions, filtering devices, constructing topology, trimming timelines, and fixing incomplete initcall records. Its `phasedef` map defines the canonical suspend/resume phase order and colors, while `errlist` defines kernel-log issue patterns.

`DevProps` stores per-device presentation metadata such as alternate names, async/sync state, extra CSS class, and extra detail strings. `DeviceNode` models parent/child topology for device hierarchy output.

`FTraceLine` normalizes individual ftrace lines into event, function-call, function-return, leaf-call, or kprobe records. It understands both function graph format and `nop` trace-event format, detects `SUSPEND START` and `RESUME COMPLETE` markers, and classifies kprobe `_cal` and `_ret` events.

`FTraceCallGraph` incrementally builds and repairs recursive function callgraphs for one task. It handles missing-depth alignment, blacklisted or over-depth functions, partial graphs, post-processing of call/return durations, slicing device callback callgraphs, matching callgraphs to devices, and converting orphan callgraphs into timeline actions.

`Timeline` computes display rows and HTML fragments for phase bands, device blocks, zoom controls, legends, and time scales. `TestProps` parses metadata and log line formats from dmesg/ftrace headers, including command lines, firmware data, tracer type, turbostat, Wi-Fi, platform info, and encoded device properties. `TestRun` wraps a `Data` object with temporary trace-event and callgraph stores. `ProcessMonitor` periodically captures process CPU-time deltas for the optional process timeline.

## Control Flow

The main block parses command-line options directly from `sys.argv`, sets fields on `sysvals`, resolves compatibility constraints, initializes signal handling, configures callgraph blacklists, calculates CPU/memory information, and either runs a utility command, re-analyzes existing logs, or executes a fresh test.

Fresh tests pass through `statusCheck()`, which verifies root access, sysfs power controls, target mode support, ftrace/kprobe availability, trace events, rtcwake, and optional helper commands. Mode strings such as `mem-s2idle` or `disk-platform` are normalized into sysfs power-state writes plus auxiliary `mem_sleep` or `disk` selections.

`runTest()` initializes the output directory and files, calls `executeSuspend()` unless only existing logs are being replayed, then calls `processData()` and HTML generation unless `-skiphtml` is active. `executeSuspend()` prepares optional display, sync, runtime PM, ftrace, kprobes, RTC wake, trace markers, turbostat, and Wi-Fi checks; writes the suspend mode or runs a command; restores test values; captures dmesg and trace logs; and appends platform metadata.

`processData()` chooses the primary parser. If usable ftrace trace events are present, `parseTraceLog()` builds `Data` objects from trace markers, `suspend_resume`, device PM callback events, kprobes, process markers, and optional callgraph lines. If modern trace events are missing, `loadKernelLog()` and `parseKernelLog()` use dmesg phase markers and `initcall_debug` messages, then `appendIncompleteTraceLog()` can attach legacy callgraph data.

After parsing, phase gaps are normalized, missing phases become failures, device filters and dev-source optimizations are applied, kernel error signatures are extracted, and `createHTML()` renders the report. Summary mode walks a directory of HTML outputs, extracts timing and issue data via `data_from_html()`, and writes summary HTML tables for tests, devices, and issues.

## Dependencies

The script uses Python standard modules including `sys`, `time`, `os`, `re`, `platform`, `signal`, `codecs`, `datetime`, `struct`, `configparser`, `gzip`, `threading`, `subprocess`, `base64`, and `traceback`.

Runtime dependencies are mostly Linux kernel interfaces and external system tools. Core paths include `/sys/power/state`, `/sys/power/mem_sleep`, `/sys/power/disk`, `/sys/kernel/tracing`, `/sys/kernel/tracing/events/power`, `/sys/module/acpi/parameters/debug_level`, `/sys/firmware/acpi/tables/FPDT`, `/dev/mem`, `/sys/devices`, and Intel PMC S0ix residency paths. Optional tools include `turbostat`, `mcelog`, `lspci`, `lsusb`, `netfix`, Wi-Fi command support, `xset`, and rtcwake-compatible RTC alarm files.

Kernel support expected by the file includes PM debug messages, ftrace, function graph tracing, kprobes, kprobes-on-ftrace, tracing markers, and power trace events. The header notes relevant kernel config options such as `CONFIG_PM_DEBUG`, `CONFIG_PM_SLEEP_DEBUG`, `CONFIG_FTRACE`, `CONFIG_FUNCTION_TRACER`, `CONFIG_FUNCTION_GRAPH_TRACER`, and `CONFIG_KPROBES`.

## Integration Points

The script integrates with the kernel through sysfs power-state writes, tracefs/debugfs ftrace controls, kprobe event files, trace markers, power trace events, ACPI FPDT tables, device runtime PM attributes, RTC wake alarms, and DMI/SMBIOS data from `/dev/mem` or `/sys/class/dmi/id`.

It integrates with pm-graph output conventions by producing per-test directories named like `suspend-yymmdd-HHMMSS`, raw `*_dmesg.txt` and `*_ftrace.txt` logs, and an HTML timeline named from host and mode. Existing log replay uses `-dmesg` and `-ftrace`; summary generation consumes generated HTML files and writes `summary.html`, `summary-devices.html`, and `summary-issues.html`.

Command-line integration is broad: normal operation runs a suspend/resume, utility commands query system state, debug options tune ftrace and callgraph capture, and config files can override settings and kprobe timeline definitions.

## Risks

Many operations require root and directly affect system power state, runtime PM settings, display state, ftrace buffers, kprobes, ACPI debug level, and RTC wake alarms. A failed run can leave useful state only if cleanup paths execute; signal handling attempts cleanup, but abrupt process termination or kernel behavior may still leave tracing or device settings changed.

Parsing relies on regular expressions for kernel log and ftrace formats. Kernel message changes, tracepoint payload changes, timestamp ordering anomalies, or missing trace markers can produce incomplete phases, incorrect device attribution, or fallback to limited dmesg parsing.

The script reads from `/dev/mem` for DMI and FPDT data when available, which is privileged and platform-sensitive. It also writes raw kernel-derived text into generated HTML; most rendering is controlled by script templates, but log embedding and device names should be treated carefully when viewing reports from untrusted systems.

The file is a large single script with global mutable state. Options interact through `sysvals`, so config-file and CLI combinations such as callgraph/dev/proc modes need compatibility checks to prevent ambiguous tracing behavior.

## Test and Build Signals

There is no build step for this Python file. Basic syntax validation can be done with `python3 -m py_compile sources/linux/tools/power/pm-graph/sleepgraph.py`.

Low-risk functional signals include `sleepgraph.py -h`, `-v`, and utility modes such as `-modes`, `-sysinfo`, or `-status`; most meaningful live checks require root and a Linux system with the relevant kernel tracing and power-management interfaces mounted.

End-to-end validation is a successful suspend/resume run that creates a test directory containing dmesg, ftrace, and HTML output, followed by successful replay via `-dmesg` and `-ftrace` and summary generation over the output directory. Parser regressions should be checked against both modern ftrace trace-event logs and legacy dmesg/initcall-debug logs because both code paths remain active.
