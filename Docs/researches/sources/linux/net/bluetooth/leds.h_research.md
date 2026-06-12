# Research: sources/linux/net/bluetooth/leds.h

## Purpose

`leds.h` is the small Bluetooth LED integration interface. It exposes HCI and Bluetooth LED lifecycle/update helpers when LED support is enabled and replaces them with inline no-ops when `CONFIG_BT_LEDS` is disabled.

This keeps the rest of the Bluetooth stack independent of LED trigger build configuration.

## Important APIs/Data Structures

- `hci_leds_update_powered(struct hci_dev *hdev, bool enabled)` updates per-device and aggregate Bluetooth power LED state when LED support is compiled in.
- `hci_leds_init(struct hci_dev *hdev)` initializes per-HCI LED triggers.
- `bt_leds_init(void)` registers global Bluetooth LED triggers.
- `bt_leds_cleanup(void)` unregisters global Bluetooth LED triggers.
- Under `#else`, each API is provided as a `static inline` empty function with the same signature.

The header does not define data structures itself; it depends on the caller already having visible declarations for `struct hci_dev` and `bool`.

## Control Flow

At compile time, `IS_ENABLED(CONFIG_BT_LEDS)` selects between the real function declarations and no-op inline definitions.

When LED support is enabled, callers link against the implementations in `leds.c`. When disabled, calls remain in source code but compile away, so HCI setup, power-state changes, and Bluetooth subsystem init/exit do not need local `#ifdef CONFIG_BT_LEDS` blocks.

## Dependencies

- `CONFIG_BT_LEDS` controls the interface selection.
- Callers must include Bluetooth/HCI headers that define `struct hci_dev` and the C boolean type before using these prototypes.
- The enabled path depends on `leds.c` being built with the Bluetooth subsystem.

## Integration Points

- HCI device initialization can always call `hci_leds_init()`.
- HCI power-state transition code can always call `hci_leds_update_powered()`.
- Bluetooth subsystem startup and shutdown can always call `bt_leds_init()` and `bt_leds_cleanup()`.
- The no-op fallback is the integration boundary that prevents LED trigger framework dependencies from leaking into non-LED Bluetooth builds.

## Risks

- Signature drift between the prototypes and no-op inline definitions would create build differences between LED-enabled and LED-disabled configurations.
- Because the header relies on external type declarations, include-order mistakes in callers can surface as unknown `struct hci_dev` or `bool` errors.
- The no-op implementation means LED-disabled builds silently drop all LED state changes; callers must not depend on side effects from these functions beyond LED behavior.
- `IS_ENABLED()` allows built-in callers to compile against either built-in or modular-style configuration, so build-system changes must keep `leds.c` availability aligned with `CONFIG_BT_LEDS`.

## Test/Build Signals

- A disabled `CONFIG_BT_LEDS` build should compile all Bluetooth callers with the inline no-op functions and without LED trigger framework linkage.
- An enabled `CONFIG_BT_LEDS` build should compile and link against `leds.c` implementations.
- Compile tests should cover include order from HCI and Bluetooth initialization files that include this header.
- Runtime LED behavior is not testable through this header alone; it is validated through the `leds.c` trigger registration and update paths.
