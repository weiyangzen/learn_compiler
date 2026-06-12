# Research: sources/linux/drivers/sbus/char/bbc_i2c.c

## Purpose
Provides the low-level BBC bootbus I2C controller driver for UltraSPARC-III platforms and exposes a small blocking client API used by the BBC environment-control code.

## Important APIs/Data Structures
Exported APIs are `bbc_i2c_getdev`, `bbc_i2c_attach`, `bbc_i2c_detach`, `bbc_i2c_writeb`, `bbc_i2c_readb`, `bbc_i2c_write_buf`, and `bbc_i2c_read_buf`. `struct bbc_i2c_bus` and `struct bbc_i2c_client` are declared in `bbc_i2c.h`. Register bit definitions model the PCF-style control/status register, including `I2C_PCF_START`, `I2C_PCF_STOP`, `I2C_PCF_IDLE`, and status bits such as `I2C_PCF_PIN` and `I2C_PCF_LRB`.

## Control Flow
Probe maps controller registers, optionally maps a bus-select register, requests the interrupt, records child platform devices, saves own/clock settings, resets the controller, and initializes BBC environment control. Read and write operations select the child bus when present, send device address and offset, wait for PIN-clear completion using an interrupt-backed waitqueue, and issue STOP on exit. Remove cleans up environment control, IRQ, mappings, and bus memory.

## Dependencies
Depends on Open Firmware platform devices, SPARC BBC register access, MMIO read/write, IRQs, waitqueues, delays, and the companion `bbc_envctrl.c` module in the same composite object.

## Integration Points
The driver matches OF nodes named `i2c` with compatible `SUNW,bbc-i2c`. Its exported client API is consumed by `bbc_envctrl.c` for MAX1617 sensors and fan controllers. The child-device table bridges OF child nodes to simple BBC I2C clients.

## Risks
All transfers are blocking and use fixed retry/timeout behavior. The client claim flag is advisory and not protected by a global lock. Error paths must unmap the correct resources, and bus-select handling assumes the child `reg` property supplies bus and address fields. A failed environment-control init tears down the whole BBC I2C probe.

## Test/Build Signals
Build as the `bbc` composite object with `CONFIG_BBC_I2C`. Runtime tests should probe a `SUNW,bbc-i2c` node, enumerate children, perform single-byte and buffer reads/writes, handle NACK/timeout paths, receive PIN interrupts, and unload cleanly.
