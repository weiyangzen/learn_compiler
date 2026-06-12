# Research: sources/linux/drivers/i2c/busses/i2c-diolan-u2c.c

## Purpose
This driver supports the Diolan U2C-12 USB-to-I2C adapter. It exposes the USB device as an I2C adapter by batching firmware command bytes over USB bulk endpoints and translating I2C messages into start, repeated start, address, byte read/write, ACK/NACK, and stop commands.

## Important APIs/Data Structures
`struct i2c_diolan_u2c` stores command output/input buffers, endpoint addresses, USB device/interface, adapter, output length, and queued command count. Firmware command and response IDs define the USB protocol. Module parameter `frequency` selects requested I2C clock. `diolan_usb_algorithm` provides `.xfer = diolan_usb_xfer`.

## Control Flow
`diolan_u2c_probe()` validates interface number/endpoints, allocates state, stores endpoint and USB metadata, initializes adapter fields, calls `diolan_init()`, and registers the adapter. Initialization flushes stale input, queries firmware version and serial, normalizes requested frequency to fast, standard, or low-speed firmware encoding, sets speed, and configures clock synchronization. `diolan_usb_xfer()` emits START, repeated STARTs for later messages, address bytes, data writes or reads with ACK/NACK decisions, adjusts SMBus block read length after the first byte, then always attempts STOP. `diolan_usb_transfer()` sends queued commands and reads one firmware response per queued command.

## Dependencies
The driver depends on USB core bulk messaging, Linux I2C core, module parameters, and Diolan U2C firmware protocol compatibility. It binds USB vendor/product `0x0abf:0x3370`.

## Integration Points
It registers through `module_usb_driver()`. Adapter parent is the USB interface device, class is `I2C_CLASS_HWMON`, and `i2c_set_adapdata()` ties transfers to USB state. Functionality includes SMBus block read and block process call.

## Risks
USB command batching depends on `olen`/`ocount` staying synchronized. NACK mapping distinguishes address-phase NACK using response index. SMBus block reads mutate `pmsg->len`, so buffer sizing must follow I2C core expectations. Startup flush is important because unretrieved firmware responses can make the adapter stop responding.

## Test/Build Signals
Build requires USB and I2C. Runtime signals include USB probe, firmware/serial logs, speed normalization, adapter registration, correct STOP on abort, response errno mapping for NACK/timeout, and disconnect cleanup via `i2c_del_adapter()` and `kfree()`.
