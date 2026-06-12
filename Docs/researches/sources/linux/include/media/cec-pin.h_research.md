# Research: sources/linux/include/media/cec-pin.h

## Purpose
This header defines the low-level CEC pin framework API. It lets simple GPIO-like hardware implement HDMI CEC by exposing operations to read and drive the CEC line and optionally monitor HPD and 5V pins.

## Important APIs/Data Structures
- `struct cec_pin_ops` contains callbacks for `read`, `low`, `high`, optional IRQ enable/disable, resource `free`, `status`, `read_hpd`, `read_5v`, and a high-level `received` message hook.
- `cec_pin_changed(struct cec_adapter *adap, bool value)` reports interrupt-detected pin voltage changes to the CEC pin framework.
- `cec_pin_allocate_adapter()` creates a `struct cec_adapter` backed by the pin operations and augments capabilities with monitor support.

## Control Flow
A driver implements `cec_pin_ops`, allocates a CEC adapter with `cec_pin_allocate_adapter()`, and registers the adapter through the CEC core. The framework manipulates the CEC line by calling `low` and `high`, samples with `read`, and uses optional IRQ callbacks or explicit `cec_pin_changed()` notifications to track transitions. Received CEC messages can be passed to the optional high-level callback.

## Dependencies
The header includes `<linux/types.h>` and `<media/cec.h>`, so it depends on the CEC adapter and message definitions. `struct seq_file` is used by the status callback through declarations available from included kernel headers.

## Integration Points
This is a bridge for CEC implementations that do not have a dedicated hardware CEC engine. It integrates with the generic CEC adapter model while allowing platform-specific GPIO, pinctrl, or register code to remain in the low-level driver.

## Risks
CEC timing is tight, so slow GPIO or interrupt handling can cause protocol errors. The `high` operation means release/open-drain behavior, not actively driving high; incorrect electrical behavior can break the bus. Optional HPD and 5V reads must return negative errors correctly. Resource cleanup must happen through `free` when the adapter is deleted.

## Test/Build Signals
Build coverage requires `CONFIG_CEC_PIN` consumers and CEC core availability. Tests should verify pin transition timing, IRQ and polling modes, transmit/receive under arbitration, HPD/5V event reporting, cleanup, and behavior when optional callbacks are absent.
