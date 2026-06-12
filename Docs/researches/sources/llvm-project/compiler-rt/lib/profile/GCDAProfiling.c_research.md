# Research: sources/llvm-project/compiler-rt/lib/profile/GCDAProfiling.c

## Purpose
This file implements GCDA file emission for LLVM gcov-style profiling instrumentation. It writes a pragmatic subset of the GCOV `.gcda` format, merges existing counters, supports path prefix rewriting, registers writeout/reset callbacks, and handles fork reset behavior.

## Important APIs/Data Structures
Important public APIs include `llvm_gcda_start_file`, `llvm_gcda_emit_function`, `llvm_gcda_emit_arcs`, `llvm_gcda_summary_info`, `llvm_gcda_end_file`, `llvm_register_writeout_function`, `llvm_writeout_files`, `llvm_register_reset_function`, `llvm_reset_counters`, `llvm_gcov_init`, `__gcov_dump`, and `__gcov_reset`. Key data structures are `fn_node`, `fn_list`, global write buffer state, and per-file globals such as `filename`, `output_file`, `cur_pos`, `file_size`, and `gcov_version`.

## Control Flow
`llvm_gcda_start_file` mangles the path through GCOV prefix settings, opens or creates the file, locks it, maps existing contents when possible, and writes the GCDA header. Function and arc emitters write tags and counters, merging existing counter data if present. `llvm_gcda_summary_info` merges and updates run counts. `llvm_gcda_end_file` writes EOF, flushes or unmaps, unlocks, closes, and frees state. Registration APIs maintain per-dynamic-object writeout and reset lists.

## Dependencies
The file depends on `InstrProfiling.h` and `InstrProfilingUtil.h`. It uses platform file APIs, mmap or Windows mapping, `lprofLockFd`, `lprofAtExit`, `lprofGetPathPrefix`, `lprofApplyPathPrefix`, and `__llvm_profile_recursive_mkdir`.

## Integration Points
This runtime is linked for gcov instrumentation, separate from raw instrprof writing but sharing utility functions and build configuration. On AIX it can initialize from `__llvm_gcov_init_func_struct` entries exposed by platform section code.

## Risks
The file notes the emitted format is only close enough for LCOV and not full GCOV fidelity. Existing-file merging assumes expected tag order and counter counts. Multi-process safety depends on file locking support; without it, writes can race. Global state means only one GCDA file is active at a time.

## Test/Build Signals
Useful signals include `.gcda` files readable by LCOV/gcov-like tools, correct accumulation across repeated runs, and no corruption when directories are created or files already exist. Build excludes this file on Fuchsia and baremetal profile configurations.
