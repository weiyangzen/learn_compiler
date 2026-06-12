# Research: sources/linux/drivers/tty/serial/serial_port.c

## Purpose
`serial_port.c` implements the internal serial-base port driver and exposes the public `uart_add_one_port()`/`uart_remove_one_port()` wrappers. It also handles per-port runtime PM autosuspend for pending TX and provides firmware property parsing helpers for UART port resources.

## Important APIs/Data Structures
- `serial_port_driver` named `"port"` binds serial-base port devices with runtime PM callbacks.
- `serial_port_runtime_suspend()` and `_resume()` coordinate TX flushing with PM autosuspend.
- `serial_base_port_startup()`/`serial_base_port_shutdown()` toggle `serial_port_device.tx_enabled`.
- Exported `uart_add_one_port()` and `uart_remove_one_port()` delegate to the serial controller registration path.
- Exported `uart_read_port_properties()` and `uart_read_and_validate_port_properties()` parse common firmware properties into `uart_port`.

## Control Flow
- Serial-base bus init registers this internal `"port"` driver.
- Port probe enables runtime PM, sets a 500 ms autosuspend delay, and opts into autosuspend.
- Runtime resume starts TX if the port is alive, TX is enabled, and the xmit FIFO is busy.
- Runtime suspend checks whether TX is still busy; if so it restarts TX, marks the device busy, and returns `-EBUSY`.
- `__uart_read_properties()` reads clock frequency, register shift/width/offset, FIFO size, loopback-test flag, serial alias ID, IRQ, and sets `UPF_SHARE_IRQ`.

## Dependencies
- Uses device core, platform/PNP/OF/property APIs, PM runtime, serial core, spinlocks, and `serial_base.h`.
- Public wrappers are exported for low-level serial drivers.

## Integration Points
- `serial_core.c` calls `serial_base_port_startup()` and shutdown when tty ports open/close.
- Low-level drivers call `uart_add_one_port()`/`uart_remove_one_port()` as their public serial-core API.
- Firmware parsing supports both platform devices and generic fwnode-backed devices.

## Risks
- Runtime PM assumes `port->state` and `port_dev->port` remain valid while the serial-base port device exists.
- TX busy detection currently considers only pending TX, as the file comment states; RX activity is not a suspend blocker here.
- Property validation differs between defaulting and validating modes; callers must choose the correct helper based on how much of `uart_port` they preinitialized.
- `reg-offset` mutates `mapbase` and `mapsize`, so repeated calls would compound the offset.

## Test/Build Signals
- Build serial core and representative drivers that call `uart_add_one_port()`.
- Runtime signals include serial-base port device binding, autosuspend/resume around writes, successful firmware property parsing for MMIO/PIO/IRQ, and clean port removal.
