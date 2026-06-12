# Research: sources/llvm-project/libcxx/utils/run-spec-benchmark

## Purpose
Builds and runs one SPEC CPU benchmark with a provided C++ compiler command, validates the SPEC result, and emits LNT flat metrics.

## Important APIs/Data Structures
The `main()` CLI accepts `--spec-dir`, `--benchmark`, `--temp-dir`, optional `--clean`, and `compiler_and_flags`. It writes a generated `spec-config.cfg` and uses paths for SPEC results, logs, and `time.txt`.

## Control Flow
The script creates a SPEC config forcing C++17 and selected portability defines, invokes `runcpu --action=build`, wraps `runcpu --action=run` in `/usr/bin/time -l`, finds CSV/log outputs, checks `Base Status` via `parse-spec-results`, emits SPEC LNT data, emits time-resource LNT data through `parse-time-output`, and optionally removes large `benchspec` artifacts.

## Dependencies
Uses Python `argparse`, `glob`, `pathlib`, `subprocess`, and `sys`. Runtime depends on SPEC CPU, `/usr/bin/time -l`, and sibling parser scripts.

## Integration Points
Connected to libc++ benchmark tests through the `%{spec_dir}` feature and LNT performance workflows.

## Risks
`compiler_and_flags` are joined into a single config string, so quoting must be supplied correctly. SPEC may return success despite benchmark errors, hence the explicit CSV check. The `/usr/bin/time -l` dependency is platform-specific.

## Test/Build Signals
Successful output is LNT metrics on stdout. Failures print SPEC logs to stderr and exit non-zero.
