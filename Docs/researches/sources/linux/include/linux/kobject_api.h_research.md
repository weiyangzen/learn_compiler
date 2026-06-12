# Research: sources/linux/include/linux/kobject_api.h

## Purpose
This compatibility header re-exports `linux/kobject.h` under an API-specific include name.

## Important APIs/Data Structures
It defines no new APIs or data structures directly. All substance comes from `struct kobject`, `struct kobj_type`, `struct kset`, kobject lifecycle APIs, sysfs hooks, and uevent helpers declared in `linux/kobject.h`.

## Control Flow
Including this file immediately includes `linux/kobject.h`; compilation then follows the normal kobject interface and lifecycle rules.

## Dependencies
Its only dependency is `linux/kobject.h`.

## Integration Points
It provides an include-level integration point for code that wants a stable or generated API include path while using the canonical kobject declarations.

## Risks
Because it is a pure wrapper, drift risk is low. The main risk is assuming it isolates a smaller API surface; it exposes the complete `kobject.h` contract.

## Test/Build Signals
Build signals are successful inclusion anywhere `linux/kobject.h` would compile. Any functional tests are inherited from kobject lifecycle, sysfs, and uevent coverage.
