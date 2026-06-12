# Research: sources/linux/drivers/net/ipa/ipa_uc.c

## Purpose

This file manages the IPA embedded microcontroller interface from the AP side. The current driver mostly initializes, powers, listens to, and notifies the microcontroller rather than offloading data-plane work to it.

## Important APIs/Data Structures

- `struct ipa_uc_mem_area` maps the 128-byte IPA SRAM shared area, with command, response, event, error, state, and interface-version fields.
- `enum ipa_uc_command`, `enum ipa_uc_response`, and `enum ipa_uc_event` define the AP-to-microcontroller command and microcontroller-to-AP message codes used by this implementation.
- `ipa_uc_interrupt_handler()` dispatches `IPA_IRQ_UC_0` events and `IPA_IRQ_UC_1` responses.
- `ipa_uc_config()`/`ipa_uc_deconfig()` enable and disable microcontroller interrupts and handle retention/power cleanup.
- `ipa_uc_power()` takes the first-boot proxy runtime PM reference while firmware initializes the microcontroller.
- `ipa_uc_panic_notifier()` sends the fatal-error command on AP crash.

## Control Flow

- `ipa_uc_config()` clears `ipa->uc_powered` and `ipa->uc_loaded`, then enables both microcontroller IPA IRQs.
- `ipa_uc_power()` takes a runtime PM reference once, marks `ipa->uc_powered`, and expects `IPA_UC_RESPONSE_INIT_COMPLETED` to release it later.
- On `IPA_IRQ_UC_1`, `ipa_uc_response_hdlr()` reads shared memory. An init-completed response marks the microcontroller loaded, enables retention, drops the autosuspend reference, and clears `uc_powered`.
- On `IPA_IRQ_UC_0`, `ipa_uc_event_handler()` logs error events, ignores log-info events, and reports unsupported event codes.
- `ipa_uc_panic_notifier()` writes `IPA_UC_COMMAND_ERR_FATAL` into shared memory, interrupts the microcontroller through `IPA_IRQ_UC`, and delays briefly for state saving.
- `ipa_uc_deconfig()` disables IRQs, disables retention if loaded, and releases any still-held proxy power reference.

## Dependencies

- IPA memory lookup for `IPA_MEM_UC_SHARED`.
- IPA interrupt helpers for enabling/disabling and dispatching microcontroller IRQs.
- Runtime PM and IPA power retention helpers.
- Register descriptors from `ipa_reg()` and `reg_bit()` for raising the microcontroller interrupt.
- Linux MMIO and delay primitives.

## Integration Points

- IPA probe/configuration calls the config path once the shared memory region is mapped.
- Modem boot or firmware-loading paths call `ipa_uc_power()` to keep IPA powered until the microcontroller reports initialization complete.
- Global panic/shutdown notification calls `ipa_uc_panic_notifier()`.
- The interrupt subsystem routes `IPA_IRQ_UC_0` and `IPA_IRQ_UC_1` into this file.

## Risks

- `ipa_uc_power()` uses a static `already` flag, so only the first boot path takes the proxy reference; repeated boot scenarios must be compatible with that policy.
- Shared memory has reserved bytes that must not be read or written; layout changes require careful compatibility checks.
- Unexpected response ordering can leave runtime PM or retention state wrong if `uc_powered`/`uc_loaded` state is mishandled.
- The panic notifier deliberately busy-waits for a short time and assumes the microcontroller is already loaded.

## Test/Build Signals

- Build signals include successful struct layout compilation and availability of `IPA_IRQ_UC` register fields.
- Runtime signals include init-completed response handling, absence of leaked runtime PM references, and logs for unsupported response/event codes.
- Crash-path validation should confirm that the fatal command is sent only when `ipa->uc_loaded` is true.
