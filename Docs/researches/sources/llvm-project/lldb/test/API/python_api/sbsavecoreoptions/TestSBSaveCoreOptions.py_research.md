# Research: sources/llvm-project/lldb/test/API/python_api/sbsavecoreoptions/TestSBSaveCoreOptions.py

## Purpose
- This Python LLDB API test belongs to the requested subset for SBSaveCoreOptions behavior for saving process core/minidump data.
- It provides direct LLDB API assertions, a helper provider, build wiring, or an executable/object fixture consumed by adjacent tests.
- Scope note: this report is based only on `sources/llvm-project/lldb/test/API/python_api/sbsavecoreoptions/TestSBSaveCoreOptions.py` from the supplied file list.

## Important APIs/Data Structures
- `SBSaveCoreOptionsAPICase`
- `SBSaveCoreOptionsAPICase.get_process_from_yaml`
- `SBSaveCoreOptionsAPICase.get_basic_process`
- `SBSaveCoreOptionsAPICase.get_basic_process_different_pid`
- `SBSaveCoreOptionsAPICase.test_plugin_name_assignment`
- `SBSaveCoreOptionsAPICase.test_default_corestyle_behavior`
- `SBSaveCoreOptionsAPICase.test_adding_and_removing_thread`
- `SBSaveCoreOptionsAPICase.test_adding_thread_different_process`
- `SBSaveCoreOptionsAPICase.test_removing_and_adding_insertion_order`
- `SBSaveCoreOptionsAPICase.test_get_current_size_in_bytes`
- `SBSaveCoreOptionsAPICase.test_get_total_in_bytes_missing_requirements`
- `SBSaveCoreOptionsAPICase.test_get_memory_regions_to_save`
- `SBError`
- `SBMemoryRegionInfo`
- `SBSaveCoreOptions`
- `eSaveCoreCustomOnly`
- `eSaveCoreUnspecified`

## Control Flow
- Test execution is organized around `SBSaveCoreOptionsAPICase`.
- Primary flow enters `SBSaveCoreOptionsAPICase.get_process_from_yaml`, `SBSaveCoreOptionsAPICase.get_basic_process`, `SBSaveCoreOptionsAPICase.get_basic_process_different_pid`, `SBSaveCoreOptionsAPICase.test_plugin_name_assignment`, `SBSaveCoreOptionsAPICase.test_default_corestyle_behavior`, `SBSaveCoreOptionsAPICase.test_adding_and_removing_thread`, `SBSaveCoreOptionsAPICase.test_adding_thread_different_process`, `SBSaveCoreOptionsAPICase.test_removing_and_adding_insertion_order` to build targets, launch or attach, stop, inspect LLDB objects, and assert outcomes as applicable.

## Dependencies
- Imports `lldb`, `lldbsuite.test.decorators:*`, `lldbsuite.test.lldbtest:*`.

## Integration Points
- Integrates with `lldbsuite.test.lldbtest.TestBase` conventions for artifacts, assertions, commands, and teardown.
- Exercises LLDB Python bindings: `SBError`, `SBMemoryRegionInfo`, `SBSaveCoreOptions`, `eSaveCoreCustomOnly`, `eSaveCoreUnspecified`.

## Risks
- thread/process timing can affect stop-state checks.

## Test and Build Signals
- Contains 227 lines and 46 assertion/expectation text markers.
