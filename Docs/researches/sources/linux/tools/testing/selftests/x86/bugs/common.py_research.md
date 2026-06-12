# Research: sources/linux/tools/testing/selftests/x86/bugs/common.py

## Purpose
This Python helper module centralizes kselftest-style utilities for x86 CPU bug mitigation tests, especially Indirect Target Selection (ITS) tests.

## Important APIs/Data Structures
It provides file readers, `/proc/cpuinfo` and `/proc/cmdline` predicates, sysfs vulnerability readers, pass/fail/unknown reporting helpers, ELF section parsing via pyelftools, patch-site decoding, Capstone initialization, drgn runtime-kernel access, and dependency skipping.

## Control Flow
Most functions are small predicates or helpers. `basic_checks_sufficient()` handles common terminal states such as missing mitigation string, `Not affected`, and expected `Vulnerable` states when mitigations are disabled.

## Dependencies
Baseline dependencies are Python, `os/sys/re/shutil`, and the kselftest Python module. Optional helpers require `elftools`, `capstone`, and `drgn`.

## Integration Points
The ITS scripts import this module for vulnerability status checks, command-line validation, vmlinux section parsing, live kernel disassembly, and `ksft` result formatting.

## Risks
`sysfs_has()` assumes `get_sysfs()` returns a string; missing vulnerability files can produce type errors in less guarded paths. Live-kernel helpers require privileged/debug-capable environments.

## Test/Build Signals
Scripts using this module emit TAP-style results through `ksft`. Missing optional modules are converted to kselftest skips by `check_dependencies_or_skip()`.
