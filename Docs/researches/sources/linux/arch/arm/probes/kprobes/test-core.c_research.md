# Research: sources/linux/arch/arm/probes/kprobes/test-core.c

## Purpose
This file is the generic ARM kprobes test harness. It validates the public kprobe and kretprobe APIs, benchmarks probe overhead, structurally checks decode tables, tracks decode coverage, builds test execution contexts, installs helper probes around generated test instructions, and compares probed execution results against unprobed reference runs.

## Important APIs/Data Structures
- API tests: `call_test_func()`, `test_kprobe()`, `test_kretprobe()`, and `run_api_tests()`.
- Benchmarking helpers: `benchmark_*()` routines, `kprobe_benchmark()`, and `run_benchmarks()`.
- Decode-table validation: `table_iter()`, `table_test_fn()`, and `table_test()`.
- Coverage analysis: `coverage_entry`, `coverage_table`, `coverage_start()`, `coverage_add()`, and `coverage_end()`.
- Test execution framework: `__kprobes_test_case_start`, `__kprobes_test_case_end_*`, `kprobes_test_case_start()`, `kprobes_test_case_end()`, `setup_test_context()`, and `check_test_results()`.
- Probe wrappers: `struct test_probe`, `register_test_probe()`, `unregister_test_probe()`, and the before/test/after probe handlers.
- Top-level entry points: `run_test_cases()` and `run_all_tests()`.

## Control Flow
The file has three major flows.

API validation:
`run_api_tests()` registers a simple kprobe and kretprobe on tiny helper functions, verifies pre/post/return handlers run, checks register values, then ensures unregistering actually removes the instrumentation effect.

Instruction simulation:
`run_test_cases()` first validates the decode table structure, then initializes coverage tracking and executes the ISA-specific test generator. Each emitted test case enters `kprobes_test_case_start()`, which parses inline metadata, determines whether the case is ARM or Thumb, sets up helper probes, and starts an alternating sequence of unprobed and probed runs. `kprobes_test_case_end()` compares the probed run against the saved reference state, repeats across condition-code and IT-state scenarios, and records pass/fail counts.

Coverage and structural analysis:
The harness walks decode tables recursively, checking parent/child mask consistency and later confirming that emitted tests matched every relevant decode entry and register-constraint variant.

## Dependencies
- Shared test DSL definitions from `test-core.h`.
- Decode table definitions and enums from `decode.h`, plus ISA-specific tables from `decode-arm.h` or `decode-thumb.h`.
- Generic kprobe infrastructure from Linux.
- ISA-specific test generators `kprobe_arm_test_cases()`, `kprobe_thumb16_test_cases()`, and `kprobe_thumb32_test_cases()`.

## Integration Points
- This is the central consumer of the entire subset’s decode/action/checker pipeline.
- `core.c` is exercised through real `register_kprobe()` and trap handling rather than only unit-style calls.
- `decode.c` and `decode.h` are structurally inspected through `table_test()` and coverage bookkeeping.
- The Makefile always includes this file in the `test-kprobes` aggregate when testing is enabled.

## Risks
- The harness depends on precise inline assembly boundaries and self-describing metadata emitted by macros in `test-core.h`. Small macro changes can invalidate parsing or control flow.
- Coverage tracking assumes the decode tables and emitted instruction corpus are synchronized. Drift between them may surface as false gaps or hidden blind spots.
- The execution framework intentionally mutates CPSR, SP, and branch targets across many scenarios. Any harness bug can look like a decoder or handler bug.

## Test/Build Signals
- `run_all_tests()` is the main build/run signal: it chooses ARM or Thumb API tests and simulation suites based on configuration, prints pass/fail totals, and optionally runs benchmarks.
- On ARMv7+ builds, coverage completeness is treated as a failure condition through `coverage_fail`.
- The file can be built as a module or invoked through `late_initcall`, so it supports both test module and built-in workflows.
