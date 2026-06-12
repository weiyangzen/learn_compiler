# Research: sources/llvm-project/lldb/test/API/commands/statistics/basic/TestStats.py

## Purpose
Comprehensive LLDB API test suite for `statistics enable`, `statistics disable`, `statistics dump`, metrics sections, DWO accounting, transcript data, summary-provider stats, multi-target stats, and plugin statistics.

## Important APIs/Data Structures
Python test/module symbols: TestCase, test_enable_disable, verify_key_in_dict, verify_key_not_in_dict, verify_keys, verify_success_fail_count, get_target_stats, get_command_stats, test_expressions_frame_var_counts, test_default_no_run, test_default_no_run_no_preload_symbols, test_default_with_run, test_memory, find_module_in_metrics, find_module_by_id_in_metrics, test_modules. LLDB commands exercised include: statistics disable; statistics enable; commands; expr patatino; expressionEvaluation; expr doesnt_exist; expr int *i = nullptr; *i; expr; expr -Z 3 -- 1; expression cannot be used with --element-count.
- LLDB command anchors: `statistics disable`, `statistics enable`, `commands`, `expr patatino`, `expressionEvaluation`, `expr doesnt_exist`, `expr int *i = nullptr; *i`, `expr`, `expr -Z 3 -- 1`, `expression cannot be used with --element-count`, `frame var`, `statistics dump`.

## Control Flow
The LLDB test harness builds or loads the fixture, drives debugger commands through `self.expect`, `self.runCmd`, direct SB API calls, or trace helper methods, then checks output substrings, errors, JSON metrics, stop reasons, or API state.

## Dependencies
json, os, re, shutil, lldb, lldbsuite.test.decorators, lldbsuite.test.lldbtest, lldbsuite.test.

## Integration Points
Integrated by LLDB dotest discovery as part of LLDB statistics command tests; it depends on adjacent fixtures and shared `lldbsuite`/trace-test helpers rather than standalone execution.

## Risks
- Tests assert exact command substrings, JSON keys, counts, or diagnostics, so LLDB output/schema wording changes require coordinated updates.

## Test and Build Signals
- Primary signal is the LLDB API test itself passing under dotest.
- Command assertions cover statistics disable, statistics enable, commands, expr patatino, expressionEvaluation, expr doesnt_exist.
- C++ compilation is part of the signal.
- Decorators encode platform or capability skip/xfail behavior.
