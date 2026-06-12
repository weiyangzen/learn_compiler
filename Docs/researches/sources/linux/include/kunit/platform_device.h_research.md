# Research: sources/linux/include/kunit/platform_device.h

## Purpose
Declares KUnit helpers for creating platform devices bound to managed test lifetimes.

## Important APIs/data structures
The public surface includes structures `completion`, `kunit`, `platform_device`, `platform_driver`; helpers `kunit_platform_device_alloc`, `kunit_platform_device_add`, `kunit_platform_device_prepare_wait_for_probe`, `kunit_platform_driver_register`. The objects are KUnit-managed test scaffolding rather than production driver state.

## Control flow
The header has no standalone control flow. KUnit tests call the declared helpers during test setup or execution; resources are tied to the `struct kunit` lifetime and cleaned up by KUnit-managed release paths.

## Dependencies
Depends on core KUnit declarations supplied by includers.

## Integration points
Integrated into KUnit test suites as helper declarations for assertions, attributes, clocks, devices, device-tree overlays, and platform devices. The helpers let tests express kernel object setup while preserving automatic cleanup.

## Risks
Tests can become misleading if helper lifetimes are bypassed, assertion formatters evaluate operands incorrectly, or fake devices/clocks/overlays leak into later tests. Some helpers are only meaningful when the relevant kernel subsystem is enabled.

## Test/build signals
Build signals include KUnit-enabled compilation and matching helper definitions. Runtime signals are TAP/KUnit output, assertion failure formatting, successful resource cleanup, and absence of leaked devices, overlays, or clocks after test completion.
