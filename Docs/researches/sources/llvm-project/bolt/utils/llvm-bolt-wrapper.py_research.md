# Research: sources/llvm-project/bolt/utils/llvm-bolt-wrapper.py

## Purpose
This Python utility compares output from two `llvm-bolt` builds by acting either as a config generator or as a wrapper executable that invokes both builds, compares logs, compares output binaries, and records timing/RSS.

## Important APIs/data structures
Important structures include config keys `BASE_BOLT`, `CMP_BOLT`, boolean comparison options, constants `PERF2BOLT_MODE`, `BOLTDIFF_MODE`, `MINIMIZE_DIFFS`, `BOLT_OUTPUT_OPTS`, and helper functions for running subprocesses, comparing logs, comparing binary sections, parsing `cmp` output, and reporting timing.

## Control flow
When invoked as `llvm-bolt-wrapper.py`, it prints an ini config. When invoked via symlink as `llvm-bolt`, `perf2bolt`, or `llvm-boltdiff`, it reads config, intercepts output options, runs base and comparison BOLT processes sequentially or in parallel, checks exit codes, optionally compares logs, optionally compares output binaries and ELF headers/sections, records timing, and cleans temporary output on success.

## Dependencies
It depends on Python standard modules, `/usr/bin/time`, `cmp`, `readelf`, `objdump`, and the two configured BOLT binaries.

## Integration points
It is used by NFC comparison workflows and can be installed as a symlink in a BOLT build directory.

## Risks
Command comparison uses external tools and assumes ELF output for detailed mismatch localization. Temporary directories are preserved on failures but removed on clean exits unless configured otherwise. Log comparison deliberately skips known variable lines.

## Test/build signals
Success prints the base BOLT output and exits with the base return code. Failures report mismatch class such as exit code, logs, headers, or binary offset/section.
