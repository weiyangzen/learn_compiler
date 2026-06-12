# Research: sources/linux/drivers/net/ipa/ipa_uc.h

## Purpose

This header declares the IPA embedded microcontroller lifecycle, power, interrupt, and panic-notification API for the IPA driver.

## Important APIs/Data Structures

- `ipa_uc_interrupt_handler()` is the interrupt entry point for microcontroller-related IPA IRQs.
- `ipa_uc_config()` and `ipa_uc_deconfig()` bracket microcontroller interrupt and retention setup.
- `ipa_uc_power()` holds a temporary runtime PM reference while microcontroller firmware initializes.
- `ipa_uc_panic_notifier()` tells the microcontroller that the AP is crashing.
- `struct ipa` is forward-declared; the detailed shared-memory representation remains private to `ipa_uc.c`.

## Control Flow

- Setup code calls `ipa_uc_config()` after IPA interrupt infrastructure is ready.
- Firmware/modem boot code calls `ipa_uc_power()` before waiting for microcontroller initialization.
- IRQ routing calls `ipa_uc_interrupt_handler()` for `IPA_IRQ_UC_0` and `IPA_IRQ_UC_1`.
- Teardown calls `ipa_uc_deconfig()`, and panic handling calls `ipa_uc_panic_notifier()`.

## Dependencies

- Requires the `enum ipa_irq_id` type to be visible before use by including code.
- Implementation depends on IPA interrupt, memory, power, register, runtime PM, and MMIO helpers.

## Integration Points

- Used by IPA core initialization and shutdown paths.
- Used by interrupt dispatch to isolate microcontroller-specific message handling.
- Used by panic notifier registration to preserve microcontroller state on AP crash.

## Risks

- The header does not expose return values for config/deconfig/panic operations, so callers rely on internal logging and state tracking.
- Incorrect include ordering could hide `enum ipa_irq_id` from prototypes.
- The documented power contract requires that an init-completed response eventually releases the proxy PM reference.

## Test/Build Signals

- Header build signal is successful inclusion from IPA interrupt and core files.
- Runtime signals include successful microcontroller interrupt enablement, init-completed handling, and clean deconfiguration with no runtime PM imbalance.
