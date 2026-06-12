# Research: sources/linux/include/linux/mfd/rave-sp.h

## Purpose
`rave-sp.h` defines the public command and event interface for the RAVE SP MFD driver. It gives child drivers a stable list of service-processor commands, helpers for packing notifier actions, an execution API for command/reply transactions, and a devm-managed event notifier registration API.

## Important APIs/Data Structures
`enum rave_sp_command` names command opcodes for firmware/bootloader version reads, boot source, board revision, GPIO state, status, watchdog control, EEPROM, backlight, reset, reset reason, I2C device status, silicon revision, event control, and the base event opcode range.

`struct rave_sp` is opaque. `rave_sp_action_pack()`, `rave_sp_action_unpack_event()`, and `rave_sp_action_unpack_value()` encode an 8-bit event and 8-bit value into the `unsigned long` action word used by the notifier chain. `rave_sp_exec()` sends a command frame and receives an optional reply. `devm_rave_sp_register_event_notifier()` registers a notifier block tied to a device lifetime.

## Control Flow
Child drivers form a command buffer whose first command byte is typically one of the `RAVE_SP_CMD_*` values, then call `rave_sp_exec()` with expected reply storage. Event consumers register a notifier block with `devm_rave_sp_register_event_notifier()`. When the core receives an event, it can pack the event ID and value into the notifier action using the inline helper; listeners unpack the same action word to dispatch behavior.

## Dependencies
The header includes `<linux/notifier.h>` and uses `struct notifier_block`. It forward-declares `struct device` and keeps the service processor object opaque. It depends on kernel integer types for `u8` and `size_t` through included headers.

## Integration Points
The command enum is the integration boundary between the RAVE SP core transport and functional child drivers such as watchdog, EEPROM, backlight, reset, GPIO/status, and board-identification users. The notifier API is the integration point for asynchronous service-processor events, with devm ownership matching normal Linux device lifetime management.

## Risks
The action packing scheme only preserves 8 bits of event and value. Future events with wider payloads cannot be represented by the helper without changing the contract. `rave_sp_exec()` takes raw buffers, so frame layout, endianness, and command/reply size validation are the caller's responsibility unless enforced in the implementation.

## Test/Build Signals
Compile signals include correct inclusion by RAVE SP child drivers and notifier users. Runtime signals include successful command/reply exchanges for version or status commands, watchdog command acceptance, notifier registration cleanup through devm, and event consumers observing the same event/value pair that the core packed.
