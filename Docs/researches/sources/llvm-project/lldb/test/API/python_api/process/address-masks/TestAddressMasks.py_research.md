# Research: sources/llvm-project/lldb/test/API/python_api/process/address-masks/TestAddressMasks.py

## Purpose
- This Python LLDB API test belongs to the requested subset for SBProcess address-mask reporting and settings.
- It provides direct LLDB API assertions, a helper provider, build wiring, or an executable/object fixture consumed by adjacent tests.
- Scope note: this report is based only on `sources/llvm-project/lldb/test/API/python_api/process/address-masks/TestAddressMasks.py` from the supplied file list.

## Important APIs/Data Structures
- `AddressMasksTestCase`
- `AddressMasksTestCase.reset_all_masks`
- `AddressMasksTestCase.test_address_masks`
- `AddressMasksTestCase.test_address_masks_target_supports_highmem_tests`
- `AddressMasksTestCase.test_address_masks_target_no_highmem`
- `LLDB_INVALID_ADDRESS_MASK`
- `SBFileSpec`
- `eAddressMaskRangeAll`
- `eAddressMaskRangeHigh`
- `eAddressMaskRangeLow`
- `eAddressMaskTypeAll`
- `eAddressMaskTypeAny`
- `eAddressMaskTypeCode`
- `eAddressMaskTypeData`
- `lldbutil.run_to_source_breakpoint`
- `skipIf(archs=['arm$'])`
- `skipIf(archs=['arm64', 'arm64e', 'aarch64'])`
- `skipIf(archs=no_match(['arm64', 'arm64e', 'aarch64']))`

## Control Flow
- Test execution is organized around `AddressMasksTestCase`.
- Primary flow enters `AddressMasksTestCase.reset_all_masks`, `AddressMasksTestCase.test_address_masks`, `AddressMasksTestCase.test_address_masks_target_supports_highmem_tests`, `AddressMasksTestCase.test_address_masks_target_no_highmem` to build targets, launch or attach, stop, inspect LLDB objects, and assert outcomes as applicable.
- Command-style interactions include `"settings set target.process.virtual-addressable-bits 0")`; `"settings set target.process.highmem-virtual-addressable-bits 0")`; `"settings set target.process.virtual-addressable-bits 15")`; `"settings set target.process.virtual-addressable-bits 0")`; `"settings set target.process.virtual-addressable-bits 15")`.

## Dependencies
- Imports `os`, `lldb`, `lldbsuite.test.decorators:*`, `lldbsuite.test.lldbtest:*`, `lldbsuite.test:lldbutil`.
- Relies on the LLDB test harness build step for same-directory fixtures.

## Integration Points
- Integrates with `lldbsuite.test.lldbtest.TestBase` conventions for artifacts, assertions, commands, and teardown.
- Exercises LLDB Python bindings: `LLDB_INVALID_ADDRESS_MASK`, `SBFileSpec`, `eAddressMaskRangeAll`, `eAddressMaskRangeHigh`, `eAddressMaskRangeLow`, `eAddressMaskTypeAll`, `eAddressMaskTypeAny`, `eAddressMaskTypeCode`, `eAddressMaskTypeData`.
- Uses `lldbsuite.test.lldbutil` helpers: `run_to_source_breakpoint`.

## Risks
- skip decorators make coverage conditional.

## Test and Build Signals
- Contains 134 lines and 21 assertion/expectation text markers.
- Decorator signals: `skipIf(archs=['arm$'])`, `skipIf(archs=['arm64', 'arm64e', 'aarch64'])`, `skipIf(archs=no_match(['arm64', 'arm64e', 'aarch64']))`.
- Explicitly marks or includes no-debug-info behavior.
- Invokes the test harness build before exercising APIs.
