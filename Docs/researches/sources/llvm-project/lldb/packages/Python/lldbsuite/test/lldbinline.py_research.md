# Research: sources/llvm-project/lldb/packages/Python/lldbsuite/test/lldbinline.py

## Purpose
This module implements LLDB inline tests, where commands embedded in source files as `//%` comments are converted into breakpoints and executed when those breakpoints are hit. It also provides a factory for generating a unittest class from an inline test file.

## Important APIs/Data Structures
- `source_type(filename)` maps C, C++, Objective-C, and Objective-C++ extensions to makefile variables.
- `CommandParser.breakpoints` holds dictionaries with `file_name`, `line_number`, `command`, and later the created `breakpoint`.
- `CommandParser.parse_one_command(line)` extracts a command after `//%` and decides whether it starts a new breakpoint command block.
- `parse_source_files()`, `set_breakpoints()`, and `handle_breakpoint()` parse files, create LLDB breakpoints, and execute stored commands for hit breakpoint IDs.
- `InlineTest` subclasses `TestBase` and provides makefile generation, build/test orchestration, command execution, breakpoint loop handling, and `check_expression()`.
- `ApplyDecoratorsToFunction()` and `MakeInlineTest()` build dynamically decorated test classes.

## Control Flow
`MakeInlineTest()` derives or accepts a test class name, applies decorators to `InlineTest._test`, creates a subclass dynamically, stores it in the caller's globals, and sets metadata such as `test_filename`, `mydir`, and `SHARED_BUILD_TESTCASE = False`. At runtime `_test()` builds a generated Makefile if needed, calls `build()`, and runs `do_test()`. `do_test()` creates a target, parses inline commands from source files, sets breakpoints, launches the process, handles each breakpoint hit by executing Python command text through `exec()`, then continues until no breakpoint-stopped thread remains.

## Dependencies
The file uses `os`, `textwrap`, `io`, `lldb`, `TestBase`, `configuration`, `lldbutil`, and decorators. It relies on LLDB SB APIs for target creation, breakpoint creation, process launch, stop reasons, frames, and expression evaluation.

## Integration Points
Inline test source files are integrated into the normal LLDB make-based build via generated Makefiles and `Makefile.rules`. The factory pattern lets individual test modules create real unittest classes with proper source-path reporting. Embedded commands can call methods on `InlineTest`, including `check_expression()`, because execution happens in the test context.

## Risks
Inline commands are executed with Python `exec()`, so malformed or unsafe inline code has full test-process privileges. `parse_source_files()` opens files without a context manager, relying on object cleanup. BuildMakefile categorizes only known source extensions and may omit unusual test sources. Breakpoint command grouping depends on whitespace before `//%`, so formatting changes can alter command attachment.

## Test/Build Signals
Passing inline tests show successful Makefile generation, build, target creation, at least one breakpoint hit, successful command assertions, and final process state stopped or exited. Failures appear as no breakpoints hit, invalid process, expression mismatch, build failure, or exceptions from embedded commands.
