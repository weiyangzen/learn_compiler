# Research: sources/linux/tools/testing/shared/linux/cpu.h

## Purpose
Provides minimal CPU hotplug macro stubs for userspace shared tests.

## Important APIs/Data Structures
Defines `cpuhp_setup_state_nocalls` as a no-op style macro.

## Control Flow
Kernel code that registers CPU hotplug states compiles, but no runtime registration occurs in userspace tests.

## Dependencies
No external dependencies in this header.

## Integration Points
Supports kernel library sources that include `<linux/cpu.h>` while being compiled into userspace test binaries.

## Risks
Any code relying on real CPU hotplug callbacks will not be exercised by this stub.

## Test/Build Signals
Consumer compilation demonstrates sufficient API coverage.
