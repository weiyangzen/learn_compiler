# Research: sources/llvm-project/lldb/packages/Python/lldbsuite/test/dotest.py

## Purpose
`dotest.py` is the main LLDB Python API test driver. It parses options, prepares environment and Python paths, discovers `Test*.py` modules, configures LLDB platforms and category skips, runs the unittest suite, and terminates LLDB cleanly.

## Important APIs/Data Structures
Utility functions include `is_exe`, `which`, `usage`, `parseExclusion`, `parseOptionsAndInitTestdirs`, `registerFaulthandler`, `setupSysPath`, `visit_file`, `visit`, support checks for dSYM, compiler, libc++/libstdc++/MSVC STL/watchpoints/Objective-C/debug-info/debugserver/fork/pexpect/DAP, `exitTestSuite`, `getVersionForSDK`, and `run_suite`.

## Control Flow
`run_suite` checks Darwin dSYM defaults, parses arguments, registers fault handling, sets Python paths and LLDB executable/module paths, initializes `lldb.SBDebugger`, optionally connects to a remote platform, creates the test build directory, computes skip categories, walks test directories, loads tests, validates the compiler, runs `unittest.TextTestRunner` once or repeatedly, records failure state, prints category failure summaries, and exits through `exitTestSuite`.

## Dependencies
It imports filesystem, logging, platform, regex, subprocess, signal, tempfile, and unittest modules. It depends on `lldbsuite`, `configuration`, `dotest_args`, `lldbtest_config`, `test_categories`, `test_result`, and support modules `seven` and `temp_file`; it imports `lldb` after path setup.

## Integration Points
This file is the bridge between command-line test invocation and the LLDB SB Python module. It sets `LLDB_TEST`, `LLDB_SRC`, `LLDBDAP_EXEC`, `LLDB_LIB_DIR`, and `LLDB_FRAMEWORK`; populates global `configuration`; and loads test cases into `configuration.suite`.

## Risks
The driver relies on global mutable configuration and environment variables, so setup order is critical. It exits the process on many failures. Test discovery assumes unique base filenames and importable test modules. Remote platform setup can reset platform state when no working directory is provided. `configuration.cmake_build_type = args.cmake_build_type.lower()` assumes an argument value exists.

## Test/Build Signals
Signals include successful LLDB executable discovery, `lldb -P` locating Python bindings, nonzero discovered test count, expected skipped category list, compiler validation, and final `LLDBTestResult`. Failures appear as missing `lldb`, missing Python module, no matching tests, invalid compiler/tool paths, or remote connection errors.
