# Research: sources/linux/lib/fault-inject-usercopy.c

## Purpose

`fault-inject-usercopy.c` defines the usercopy-specific fault injection site and exposes configuration for intentionally failing usercopy operations.

## Important APIs and Data Structures

- `fail_usercopy.attr` is a `struct fault_attr` initialized with `FAULT_ATTR_INITIALIZER`.
- `setup_fail_usercopy()` parses the `fail_usercopy=` boot parameter.
- `fail_usercopy_debugfs()` creates debugfs controls when enabled.
- `should_fail_usercopy()` is the exported predicate used by usercopy code.

## Control Flow

At boot, `fail_usercopy=` is parsed through the generic `setup_fault_attr()` helper. During late init with debugfs support, a `fail_usercopy` debugfs directory is created for runtime tuning. Each usercopy check calls `should_fail_usercopy()`, which delegates to `should_fail()` with size `1` and returns whether the caller should force failure.

## Dependencies

The file depends on the generic fault injection framework, the usercopy fault-injection header, boot `__setup`, late initcalls, debugfs support through `fault_create_debugfs_attr()`, and GPL symbol export.

## Integration Points

Usercopy hardening or copy routines can call `should_fail_usercopy()` to exercise failure paths. Operators can configure behavior through the boot argument or debugfs files created by the generic framework.

## Risks

The effective behavior is almost entirely controlled by the shared `fault_attr`; misconfigured probability, interval, or times values can make tests flaky. Without `CONFIG_FAULT_INJECTION_DEBUG_FS`, runtime tuning is absent. Because size is always `1`, byte-count based space behavior is coarse.

## Test and Build Signals

Build requires fault injection usercopy support. Signals include parsing `fail_usercopy=`, the debugfs directory appearing when configured, `should_fail_usercopy()` returning false with default zero probability, and deterministic failure when probability/times/interval settings are forced to fail.
