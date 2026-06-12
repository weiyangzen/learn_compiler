# Research: sources/linux/tools/testing/cxl/config_check.c

## Purpose

`config_check.c` enforces kernel configuration prerequisites for cxl_test modules at build time. It prevents loading a partially supported mock CXL stack.

## Important APIs/Data Structures

`check()` contains `BUILD_BUG_ON()` assertions for required symbols. Required settings include 64-bit build, CXL bus/acpi/pmem as modules, region invalidation test, NVDIMM security test, debugfs, and memory hotplug.

## Control Flow

The file only defines `check()`. When linked into each test module, the compiler evaluates the `BUILD_BUG_ON()` expressions and fails the build if prerequisites are not met.

## Dependencies

It depends on `<linux/bug.h>` and kernel config macros such as `IS_ENABLED()` and `IS_MODULE()`.

## Integration Points

`Kbuild` links this object into multiple CXL test modules. It acts as a common guardrail before the mock drivers are built or loaded.

## Risks

The checks are intentionally strict; valid partial test scenarios may be rejected if they do not meet the full suite's expectations. If new cxl_test dependencies are added elsewhere and not listed here, failures may move from build time to runtime.

## Test/Build Signals

The primary signal is compilation: success means all asserted config requirements passed, while failure points directly at the unmet `BUILD_BUG_ON()` expression.
