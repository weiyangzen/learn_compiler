# Research: sources/linux/tools/perf/pmu-events/arm64_metrics.py

## Purpose

This Python script is a command-line generator for ARM64 perf metric JSON. Given a vendor, model, and pmu-events tree root, it loads the matching ARM64 event directory and emits either metric definitions or metric-group descriptions. In this file, the generated metric set is currently the privilege-level cycle breakdown returned by `common_metrics.Cycles()`.

## Important APIs/Data Structures

Important callable elements and imported APIs:

- `main()`: parses command-line arguments, loads model events, builds a metric group, and prints JSON.
- Local `dir_path(path: str) -> str`: argparse type validator that accepts existing directories and raises `argparse.ArgumentTypeError` otherwise.
- `_args`: module-level storage for parsed arguments.
- `argparse.ArgumentParser`: defines `-metricgroups`, `vendor`, `model`, and `events_path`.
- `LoadEvents(directory)`: imported from `metric`; loads event definitions from the computed ARM64 model directory.
- `MetricGroup("", [Cycles()])`: wraps the common cycles metric group inside a top-level metric group.
- `JsonEncodeMetric(...)` and `JsonEncodeMetricGroupDescriptions(...)`: encode either full metrics or metric group descriptions.

## Control Flow

Execution starts under the `if __name__ == '__main__': main()` guard. `main()` defines the directory validator, configures argparse, and parses arguments into `_args`. It computes `directory` as `<events_path>/arm64/<vendor>/<model>/`, calls `LoadEvents(directory)`, constructs `all_metrics` containing `Cycles()`, then prints one of two JSON encodings depending on whether `-metricgroups` was supplied.

## Dependencies

The script depends on Python 3, the standard `argparse` and `os` modules, the local `metric` module, and `common_metrics.Cycles`. It also depends on the filesystem layout of the pmu-events tree, specifically an `arm64/<vendor>/<model>/` directory under the provided events root.

## Integration Points

This script integrates with perf's metric generation workflow. It is an ARM64-specific entry point that reuses common metric definitions from `common_metrics.py` and event-loading/encoding primitives from `metric`. Generated output is intended for downstream perf metric JSON consumers or build steps that materialize metric data.

## Risks

The script only validates that `events_path` is a directory; it does not explicitly validate that the computed vendor/model directory exists before passing it to `LoadEvents`. The global `_args` is simple but unnecessary state. Because the metric set is hardcoded to `Cycles()`, adding more ARM64 metrics requires editing this script or extending the composition pattern. Output mode is controlled by a nonstandard single-dash long option `-metricgroups`, which callers must match exactly.

## Test/Build Signals

Useful signals include running the script with a known ARM64 vendor/model directory and confirming it emits valid JSON. Both modes should be tested: default metric encoding and `-metricgroups` description encoding. Error-path tests should cover a nonexistent `events_path` and an invalid vendor/model directory passed through to `LoadEvents`.
