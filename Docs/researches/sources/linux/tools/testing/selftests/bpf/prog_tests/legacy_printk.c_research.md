# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/legacy_printk.c

## Purpose
Tests legacy and non-legacy BPF printk behavior selected through autoloaded program variants.

## Important APIs/Data Structures
Uses `test_legacy_printk.skel.h`, `bpf_program__set_autoload`, `bpf_map__fd`, `bpf_map_update_elem`, `bpf_map_lookup_elem`, and skeleton attach/load helpers. A PID map selects events from the current test process and a result map reports observed printk behavior.

## Control Flow
`execute_one_variant()` opens the skeleton, enables either the legacy or modern variant, loads and attaches, updates the PID map, triggers the program path, and reads the result map. The top-level test runs both variants.

## Dependencies
Depends on generated tracing programs, printk helper behavior in the kernel, and map access through libbpf.

## Integration Points
Integrates libbpf autoload selection with runtime tracing and map-based result reporting in the prog_tests suite.

## Risks
Trace triggering must happen while the skeleton is attached and filtered to the current PID. Kernel printk behavior can vary with helper compatibility changes.

## Test/Build Signals
Passing requires skeleton open/load/attach success, PID map update success, result map lookup success, result value greater than zero, and successful execution of both legacy and modern variants.
