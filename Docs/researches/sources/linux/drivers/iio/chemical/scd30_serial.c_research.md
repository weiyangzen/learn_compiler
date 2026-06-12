# Research: sources/linux/drivers/iio/chemical/scd30_serial.c

## Purpose
This file provides the serdev/Modbus transport for SCD30. It adapts the same core command interface used by I2C to serial frames, manages asynchronous receive buffering, and opens/configures the UART.

## Important APIs/Data Structures
`struct scd30_serdev_priv` tracks a completion, receive buffer pointer, expected byte count, and current byte count. `scd30_serdev_command()` builds Modbus-like read or write frames. `scd30_serdev_receive_buf()` is the serdev receive callback that completes a transaction when the expected response length arrives.

## Control Flow
Probe allocates private state, installs serdev ops, opens the device, configures 19200 baud, disables flow control, sets no parity, obtains an optional firmware-node IRQ, and calls `scd30_probe(dev, irq, KBUILD_MODNAME, priv, scd30_serdev_command)`. Each command writes a request, waits up to `SCD30_SERDEV_TIMEOUT`, then validates echoed write frames or read response size and CRC16.

## Dependencies
It depends on serdev, completions, CRC16, unaligned endian helpers, firmware-node IRQ lookup, IIO core for `iio_priv()`, and `scd30.h`.

## Integration Points
The driver binds the same `sensirion,scd30` compatible as the I2C adapter but on a serdev bus. It imports `IIO_SCD30` and reuses `scd30_pm_ops` from the core.

## Risks
Serial framing is stateful and uses a single outstanding receive buffer; unexpected bytes before a transaction are dropped. Timeouts are short, so slow UART setup or delayed sensor responses can fail. Write commands require exact echo matching, making line noise or framing differences visible as `-EIO`.

## Test/Build Signals
Build should resolve the SCD30 core namespace import. Runtime validation includes successful serdev open/configuration, firmware version log from core probe, direct channel reads over UART, optional IRQ-triggered reads, and clean suspend/resume restarts.
