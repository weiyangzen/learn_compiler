# Research: sources/llvm-project/lldb/tools/intel-features/intel-mpx/test/TestMPXTable.py

## Purpose

`TestMPXTable.py` is an LLDB Python test for the `mpx-table show` and `mpx-table set` commands.

## Important APIs and Data Structures

- `TestMPXTable` derives from `TestBase`.
- `test_show_command` is decorated to require Linux, i386/x86_64, and GCC 5+ while skipping clang.
- `test_set_command` builds and exercises bound-table modification.
- Uses `configuration.lldb_libs_dir`, `plugin load`, `line_number`, `lldbutil.run_break_set_by_file_and_line`, `runCmd`, and `expect`.

## Control Flow

Each test builds the MPX-instrumented inferior, skips if `liblldbIntelFeatures.so` is absent, loads the plugin, selects `a.out`, sets breakpoints, runs the program, skips if MPX is unsupported at runtime, then executes `mpx-table` commands and checks expected output or errors. The show test verifies in-scope/out-of-scope pointer behavior across breakpoints; the set test writes known lower/upper bounds and verifies them by showing again.

## Dependencies

Depends on LLDB test framework modules, the MPX plugin shared library, `main.cpp`, the Makefile build flags, Linux x86 hardware/kernel support, and GCC MPX support.

## Integration Points

Validates the plugin registered by `cli-wrapper.cpp` and implemented in `cli-wrapper-mpxtable.cpp` from a user-facing LLDB session.

## Risks

`test_set_command` lacks the same decorators as `test_show_command`, so it may run on unsupported compilers/platforms unless filtered elsewhere. The test relies on deprecated MPX toolchain/runtime support and exact output substrings.

## Test and Build Signals

Test signals include plugin file discovery, successful `plugin load`, breakpoint stops at four annotated lines, expected `mpx-table show` output, invalid pointer errors, and successful bounds overwrite/readback.
