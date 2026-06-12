# Research: sources/linux/tools/testing/cxl/cxl_acpi_test.c

## Purpose

`cxl_acpi_test.c` provides a watermark symbol for the mocked `cxl_acpi` module so cxl_test can verify it linked against the test module rather than the normal driver.

## Important APIs/Data Structures

The file includes `watermark.h` and invokes `cxl_test_watermark(cxl_acpi)`. The macro generates `cxl_acpi_test()` and exports it from the module.

## Control Flow

The generated function logs a debug message with `KBUILD_MODNAME` and returns zero when called. There is no other runtime logic in this source file.

## Dependencies

It depends on `watermark.h`, module export support, and printk debugging.

## Integration Points

`tools/testing/cxl/Kbuild` links this object into the mocked `cxl_acpi` module. Other cxl_test pieces can call the exported symbol to validate linkage.

## Risks

This file has no independent behavioral test logic; its value depends on callers actually checking the watermark. Name drift between module and macro invocation would break symbol expectations.

## Test/Build Signals

Build success confirms the generated function exported correctly. Runtime debug logs from `cxl_acpi_test()` and a zero return confirm the mocked module is in use.
