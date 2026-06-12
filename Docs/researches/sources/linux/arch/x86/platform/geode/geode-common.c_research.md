# Research: sources/linux/arch/x86/platform/geode/geode-common.c

## Purpose
This file provides reusable helpers for Geode boards to describe GPIO-based restart buttons and LEDs as software-node-backed platform devices.

## Important APIs/Data Structures
- `geode_create_restart_key()` registers a `gpio-keys-polled` device with a `KEY_RESTART` binding.
- `geode_create_leds()` builds a set of software nodes and registers one `leds-gpio` device.
- Shared static software nodes model the CS5535 GPIO chip and child logical devices.
- `struct geode_led` from the companion header carries pin number and default state.

## Control Flow
- Callers must create the restart key first because it establishes the shared GPIO-chip software node.
- `geode_create_restart_key()` registers a fixed node group, then creates the platform device.
- `geode_create_leds()` allocates node/property arrays dynamically, creates one child node per LED, registers the node group, and then registers the `leds-gpio` platform device.
- Allocation or registration failures unwind local allocations and, for restart-key setup, unregister the node group.

## Dependencies
- Uses software-node, property-entry, GPIO machine-description, input, LED, and platform-device frameworks.
- Assumes the board GPIO provider appears as `cs5535-gpio`.

## Integration Points
- This is the common board-to-generic-driver adapter used by `alix.c`, `geos.c`, and `net5501.c`.
- Registered devices are consumed by generic GPIO key and LED drivers rather than board-specific drivers.

## Risks
- Ordering matters: LED creation assumes the shared GPIO-chip node already exists.
- The implementation caps LEDs at `MAX_LEDS == 3`; callers exceeding that fail.
- Software-node names and GPIO polarity are hard-coded and must stay aligned with the underlying CS5535 GPIO driver.

## Test/Build Signals
- Built when `CONFIG_GEODE_COMMON` is enabled.
- Runtime failures print specific errors for software-node registration or platform-device creation.
- Success is observable through generic input and LED subsystem registration, not through a dedicated self-test.
