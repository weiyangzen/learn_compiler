# Research: sources/llvm-project/lldb/packages/Python/lldbsuite/test/lldbtest.py

## Purpose
This is the central LLDB Python test base module. It defines common assertion messages, file/process helpers, SBValue checking, session logging, local and remote subprocess wrappers, the base unittest fixture lifecycle, build integration, command execution helpers, variant expansion, and the final `TestBase` class used by most LLDB tests.

## Important APIs/Data Structures
- Message helpers such as `CMD_MSG`, `COMPLETION_MSG`, `EXP_MSG`, and `SETTING_MSG` standardize assertion output.
- Utility functions include `line_number()`, `get_line()`, `pointer_size()`, `is_exe()`, `which()`, `getsource_if_available()`, `builder_module()`, and `remove_file()`.
- `ValueCheck` recursively validates `SBValue` name, value, type, summary, children, and dereference results.
- `recording` captures command/session traces and mirrors them to stderr when tracing is enabled.
- `_LocalProcess` and `_RemoteProcess` present a common launch/terminate interface for subprocesses on host or remote platform.
- `Base` handles class setup/teardown, build directory paths, log channels, remote working directories, debugger creation/destruction, subprocess cleanup, build commands, platform/compiler predicates, and session dump behavior.
- `TestVariant`, `_expand_test_variants()`, `_test_variants`, and `LLDBTestCaseFactory` implement debug-info and custom test-method variant expansion.
- `TestBase` extends `Base` with default LLDB setup commands, target/process/thread/frame accessors, shared-library registration, command matching, completions, FileCheck helpers, expression and variable path expectations, SB error/state assertions, and target creation.

## Control Flow
At import time the module reads environment variables for command tracing and cleanup behavior and defines constants and classes. `LLDBTestCaseFactory` rewrites test methods when classes are created, expanding debug-info categories and registered variants. `Base.setUpClass()` computes `mydir`, changes into the test source directory, and creates a platform context. `Base.setUp()` creates build/log directories, initializes state flags, creates an `SBDebugger`, command interpreter, result object, remote working directory, and log channels. `TestBase.setUp()` then runs standard LLDB setup commands, forces synchronous mode, refreshes command objects, and applies variant settings. Teardown kills target processes, deletes targets, runs hooks and cleanup, terminates subprocesses, destroys the debugger, and validates module-cache cleanup.

## Dependencies
The module uses many standard Python libraries: `abc`, `functools.wraps`, `gc`, `io`, `json`, `os.path`, `re`, `shutil`, `shlex`, `signal`, `subprocess`, `sys`, `time`, `datetime`, `traceback`, typing, and `unittest`. LLDB-specific dependencies include `lldb`, `configuration`, `cpu_feature`, `decorators`, `lldbplatformutil`, `lldbtest_config`, `lldbutil`, `test_categories`, `encoded_file`, `funcutils`, and `build_exception`.

## Integration Points
This file is the primary integration surface for LLDB tests, `dotest.py`, platform builder plugins, LLDB SB APIs, remote platform support, logging channels, `FileCheck`, `yaml2obj`, `yaml2macho-core`, and test decorators. Smaller modules in this group inherit from or delegate to `TestBase`, including benchmark, inline, pexpect, gdb-remote, proxy, reverse, and arm64e bases.

## Risks
The file owns broad global state and many environment-dependent paths, making failures sensitive to test runner initialization. Build behavior depends on platform builder plugins and configuration globals being populated. `LLDBTestCaseFactory` dynamically rewrites methods, so decorators and attributes must be preserved carefully. Teardown is complex and order-sensitive because it must kill processes, run hooks, delete targets, and destroy SB objects. Some helpers shell out to external tools and may raise build-specific exceptions. Cleanup and logging behavior changes with environment variables such as `LLDB_DO_CLEANUP`, `LLDB_COMMAND_TRACE`, and launch retry controls.

## Test/Build Signals
Signals span the whole suite: successful build commands, valid debugger/command interpreter objects, command return success, expected command output, correct completion lists, passing `FileCheck`, valid SB errors/states, correct expression/variable checks, clean target deletion, empty module cache, and retained logs on failures. Build failures are wrapped as `build_exception.BuildError`, while command failures include captured LLDB output/error text.
