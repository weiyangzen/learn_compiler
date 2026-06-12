# Research: sources/linux/include/kunit/of.h

## Purpose
Declares KUnit helpers for applying, finding, and releasing device-tree overlays during tests.

## Important APIs/data structures
The public surface includes structures `device_node`, `kunit`; helpers `of_node_put_kunit`, `of_overlay_fdt_apply_kunit`; macros `of_overlay_begin`, `of_overlay_end`, `OF_OVERLAY_DECLARE`, `of_overlay_apply_kunit`. The objects are KUnit-managed test scaffolding rather than production driver state.

## Control flow
The header has no standalone control flow. KUnit tests call the declared helpers during test setup or execution; resources are tied to the `struct kunit` lifetime and cleaned up by KUnit-managed release paths.

## Dependencies
Depends on `kunit/test.h` and on core KUnit types from `kunit/test.h` or related headers. Device/OF helpers also rely on the driver core or device-tree APIs named by their includes.

## Integration points
Integrated into KUnit test suites as helper declarations for assertions, attributes, clocks, devices, device-tree overlays, and platform devices. The helpers let tests express kernel object setup while preserving automatic cleanup.

## Risks
Tests can become misleading if helper lifetimes are bypassed, assertion formatters evaluate operands incorrectly, or fake devices/clocks/overlays leak into later tests. Some helpers are only meaningful when the relevant kernel subsystem is enabled.

## Test/build signals
Build signals include KUnit-enabled compilation and matching helper definitions. Runtime signals are TAP/KUnit output, assertion failure formatting, successful resource cleanup, and absence of leaked devices, overlays, or clocks after test completion.
