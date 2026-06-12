# Research: sources/llvm-project/lldb/tools/intel-features/intel-mpx/test/README.txt

## Purpose

`README.txt` explains where to place the MPX table command test inside the LLDB test-suite hierarchy.

## Important APIs and Data Structures

- Instructs creation of `packages/Python/lldbsuite/test/functionalities/plugins/commands/mpxtablecmd`.
- Instructs copying this directory contents there.

## Control Flow

Users manually copy the test files into the expected LLDB test-suite location before running the test.

## Dependencies

Depends on the historical LLDB test-suite layout and Python test harness.

## Integration Points

Provides setup guidance for `TestMPXTable.py`, `Makefile`, and `main.cpp`.

## Risks

The manual copy instruction can drift from current LLDB test discovery paths. It does not mention system prerequisites such as Linux x86, GCC MPX, MPX libraries, or the plugin shared library.

## Test and Build Signals

Documentation signal is that following the path instructions makes the test discoverable. Test signal is the test harness finding and running `TestMPXTable.py`.
