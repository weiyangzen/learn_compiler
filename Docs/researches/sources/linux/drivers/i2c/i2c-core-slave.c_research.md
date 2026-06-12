# Research: sources/linux/drivers/i2c/i2c-core-slave.c

## Purpose

This file implements the I2C core support for slave-mode clients. It registers and unregisters slave callbacks with adapters, emits slave event tracepoints, and detects whether firmware describes an own-slave address.

## Important APIs/Data Structures

- `i2c_slave_register` validates a client and callback, records `client->slave_cb`, and calls the adapter algorithm's `reg_slave` method.
- `i2c_slave_unregister` calls `adapter->algo->unreg_slave` and clears `client->slave_cb` on success.
- `i2c_slave_event` invokes the registered callback and traces the event/result.
- `i2c_detect_slave_mode` scans firmware children for `I2C_OWN_SLAVE_ADDRESS` in the `reg` property.
- The file creates tracepoints from `trace/events/i2c_slave.h`.

## Control Flow

- Registration rejects missing clients/callbacks, warns if `I2C_CLIENT_SLAVE` was not set, applies strict 7-bit address validation unless ten-bit addressing is used, and verifies adapter slave support.
- The root adapter lock is held around `reg_slave` and `unreg_slave` so slave registration is serialized against other bus operations.
- If adapter registration fails, the callback pointer is cleared and an error is logged.
- Slave events are dispatched directly to the client's callback and traced if slave tracing is enabled.
- Firmware detection handles OF nodes; ACPI slave mode is explicitly not implemented and only emits debug output.

## Dependencies

- Public I2C client and adapter structures, particularly algorithm callbacks `reg_slave` and `unreg_slave`.
- Address validation from `i2c-core-base.c` via `i2c_check_7bit_addr_validity_strict`.
- Firmware property APIs and DT binding constants.
- I2C slave tracepoint definitions.

## Integration Points

- Slave-function drivers such as `i2c-slave-eeprom.c`, `i2c-slave-testunit.c`, and SMBus host-notify support use these registration APIs.
- Bus-controller drivers must implement algorithm slave callbacks for this layer to work.
- Adapter drivers can call `i2c_detect_slave_mode` during probe to decide whether to enable hardware slave support.

## Risks

- Registering a client without `I2C_CLIENT_SLAVE` is allowed with a warning, but can collide with normal master-mode clients at the same address.
- The callback is invoked in the adapter driver's slave-event context, so callback implementations must obey the adapter's locking and sleep constraints.
- ACPI systems are not supported for automatic slave-mode detection in this file.
- A failed unregister leaves the callback pointer set, so callers need to handle adapter errors carefully.

## Test/Build Signals

- Build signal: depends on I2C slave tracepoint generation and `CONFIG_I2C_SLAVE` integration.
- Runtime signal: a slave driver can register, receive events, and unregister without stale callbacks.
- Negative signal: adapters without `reg_slave` or `unreg_slave` return `-EOPNOTSUPP`.
- Trace signal: enabled `i2c_slave` tracepoints show event values and callback return codes.
