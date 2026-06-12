# Research: sources/llvm-project/lldb/test/API/python_api/sbdata/TestSBData.py

## Purpose
- This Python LLDB API test belongs to the requested subset for SBData creation, endian-aware extraction, and byte append behavior.
- It provides direct LLDB API assertions, a helper provider, build wiring, or an executable/object fixture consumed by adjacent tests.
- Scope note: this report is based only on `sources/llvm-project/lldb/test/API/python_api/sbdata/TestSBData.py` from the supplied file list.

## Important APIs/Data Structures
- `SBDataAPICase`
- `SBDataAPICase.setUp`
- `SBDataAPICase.test_byte_order_and_address_byte_size`
- `SBDataAPICase.test_byte_order_and_address_byte_size_with_ownership`
- `SBDataAPICase.test_with_run_command`
- `SBDataAPICase.assert_data`
- `SBData`
- `SBError`
- `SBStream`
- `eBasicTypeInt`
- `eBasicTypeInvalid`
- `eByteOrderBig`
- `eByteOrderLittle`
- `eStopReasonBreakpoint`
- `lldbutil.get_stopped_thread`
- `lldbutil.run_break_set_by_file_and_line`

## Control Flow
- Test execution is organized around `SBDataAPICase`.
- Primary flow enters `SBDataAPICase.setUp`, `SBDataAPICase.test_byte_order_and_address_byte_size`, `SBDataAPICase.test_byte_order_and_address_byte_size_with_ownership`, `SBDataAPICase.test_with_run_command`, `SBDataAPICase.assert_data` to build targets, launch or attach, stop, inspect LLDB objects, and assert outcomes as applicable.
- Command-style interactions include `"file " + self.getBuildArtifact("a.out"), CURRENT_EXECUTABLE_SET)`; `"run", RUN_SUCCEEDED)`; `"n")`; `"n")`; `"n")`.

## Dependencies
- Imports `math:fabs`, `lldb`, `lldbsuite.test.decorators:*`, `lldbsuite.test.lldbtest:*`, `lldbsuite.test:lldbutil`.
- Relies on the LLDB test harness build step for same-directory fixtures.

## Integration Points
- Integrates with `lldbsuite.test.lldbtest.TestBase` conventions for artifacts, assertions, commands, and teardown.
- Exercises LLDB Python bindings: `SBData`, `SBError`, `SBStream`, `eBasicTypeInt`, `eBasicTypeInvalid`, `eByteOrderBig`, `eByteOrderLittle`, `eStopReasonBreakpoint`.
- Uses `lldbsuite.test.lldbutil` helpers: `get_stopped_thread`, `run_break_set_by_file_and_line`.

## Risks
- thread/process timing can affect stop-state checks.

## Test and Build Signals
- Contains 463 lines and 129 assertion/expectation text markers.
- Explicitly marks or includes no-debug-info behavior.
- Invokes the test harness build before exercising APIs.
