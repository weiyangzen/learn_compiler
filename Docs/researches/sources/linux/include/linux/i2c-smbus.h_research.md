# Research: sources/linux/include/linux/i2c-smbus.h

## Purpose
This header declares SMBus-specific I2C helpers for alert response handling, Host Notify slave support, and SPD write-protect registration.

## Important APIs/Data Structures
`struct i2c_smbus_alert_setup` provides an optional IRQ number for an SMBus Alert Response Address client. `i2c_new_smbus_alert_device()` creates the alert client and `i2c_handle_smbus_alert()` processes alerts. When both SMBus and I2C slave support are enabled, `i2c_new_slave_host_notify_device()` and `i2c_free_slave_host_notify_device()` manage Host Notify support. When SMBus and DMI are enabled, `i2c_register_spd_write_disable()` and `i2c_register_spd_write_enable()` manage SPD write access policy for an adapter.

## Control Flow
Bus drivers or board code create an SMBus alert device, optionally with IRQ handling. Alert processing reads the alert response and dispatches to the relevant client driver. Host Notify helpers create a slave-mode responder when supported. SPD write registration updates adapter policy according to platform DMI information.

## Dependencies
The header depends on `linux/i2c.h`, spinlocks, workqueues, and config combinations `CONFIG_I2C_SMBUS`, `CONFIG_I2C_SLAVE`, and `CONFIG_DMI`.

## Integration Points
It integrates with SMBus alert protocol clients, I2C slave-mode Host Notify, DIMM SPD EEPROM protection policy, and adapter drivers that either handle alert interrupts directly or delegate to the smbus_alert client.

## Risks
Disabled Host Notify support returns `ERR_PTR(-ENOSYS)`, so callers must use `IS_ERR()` rather than only NULL checks. Alert IRQ ownership must be clear between smbus_alert and the bus driver. SPD write policy changes are platform-sensitive and should not be applied blindly.

## Test/Build Signals
Build all relevant config combinations. Runtime signals include alert response dispatch, IRQ and polling alert handling, Host Notify device creation/free, and SPD write enable/disable behavior on DMI-matched systems.
