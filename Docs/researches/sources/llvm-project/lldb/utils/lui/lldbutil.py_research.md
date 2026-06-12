# Research: sources/llvm-project/lldb/utils/lui/lldbutil.py

## Purpose
Provides miscellaneous LLDB Python utility functions used by the LUI curses frontend and LLDB-style tests. It centralizes executable lookup, disassembly text extraction, enum-to-string conversion, breakpoint command parsing, thread/frame/register inspection, and SBValue formatting.

## Important APIs/Data Structures
`is_exe`, `which`, `disassemble`, `int_to_bytearray`, `bytearray_to_int`, `get_description`, enum helpers, breakpoint helpers such as `run_break_set_by_file_and_line`, thread helpers such as `get_stopped_threads`, stack helpers such as `print_stacktrace`, and formatter classes `BasicFormatter`, `ChildVisitingFormatter`, `RecursiveDescentFormatter`.

## Control Flow
Most functions are direct adapters around LLDB SB APIs. Breakpoint helpers build textual LLDB commands, delegate execution/matching to a test object, normalize the regex match dictionary, then assert expected file, line, symbol, module, and location counts. Stack and register functions iterate SBThread, SBFrame, and SBValue collections and print or return extracted fields.

## Dependencies
Depends on Python `os`, `sys`, and `io`, plus the LLDB Python module. The breakpoint helpers also depend on a test harness object exposing `match` and assertion methods.

## Integration Points
Imported by the LUI windows for process-state names and breakpoint-location descriptions. It is also shaped like LLDB test-suite support code, so callers can reuse it from debugger scripts without depending on curses UI classes.

## Risks
The byte conversion helpers contain duplicate `bytesize == 4` branches where the second was likely intended for 8-byte integers. Some code uses Python-2-era assumptions such as `ord(x)` over packed bytes and `struct.unpack(fmt, str(bytes))`, which are fragile under Python 3. Regex parsing of command output can break if LLDB output changes.

## Test/Build Signals
No direct test target is declared here. Validation comes from importing the module with LLDB available, using it in LUI, and exercising LLDB tests or scripts that set breakpoints, continue processes, and format stack/register data.
