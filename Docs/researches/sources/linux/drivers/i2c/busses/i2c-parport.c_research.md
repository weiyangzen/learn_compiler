# Research: sources/linux/drivers/i2c/busses/i2c-parport.c

## Purpose
`i2c-parport.c` bit-bangs I2C over legacy PC parallel ports using `i2c-algo-bit`. It supports several adapter wiring types, optional SMBus Alert for one adapter family, and dynamic attach/detach through the parport subsystem.

## Important APIs/Data Structures
`struct lineop` describes a single line operation: bit value, parallel-port register, and inversion. `struct adapter_parm` groups SDA/SCL set/get/init operations and an SMBus-alert flag for each supported adapter type. `struct i2c_par` holds the claimed parport device, `i2c_adapter`, bit-bang algorithm data, optional alert client, and list node.

Important functions are `line_set()`, `line_get()`, `parport_setscl()`, `parport_setsda()`, `parport_getscl()`, `parport_getsda()`, `i2c_parport_attach()`, `i2c_parport_detach()`, and `i2c_parport_irq()`.

## Control Flow
The parport driver calls `i2c_parport_attach()` for matching ports. Attach validates the `type` module parameter and selected port numbers, allocates state, registers and exclusively claims the parport device, initializes the bit-bang adapter, drives SDA/SCL high, applies adapter-specific init/power bits, registers the I2C bus with `i2c_bit_add_bus()`, optionally registers an SMBus Alert Response Address client, and stores the adapter in a global list. Detach walks the list, unregisters alert and I2C devices, powers down adapter-specific init bits, releases/unregisters the parport device, and frees memory.

## Dependencies
The file depends on the parport subsystem, `i2c-algo-bit`, SMBus alert helpers, module parameters, list management, mutexes, and optional interrupt callbacks from parport. It uses direct parport data/status/control accessors rather than MMIO.

## Integration Points
Module parameters `parport[]` and `type` select which physical ports and adapter wiring to use. The I2C adapter is classed for hardware monitoring and named `Parallel port adapter`. SMBus Alert integrates through `i2c_new_smbus_alert_device()` and parport IRQ enablement for adapter type 4.

## Risks
The global `type` parameter controls all adapters and is also used during detach, so mixed adapter types are not supported. Some adapter definitions cannot read SCL; the driver slows bit-banging and disables clock-stretch sensing for those. Parallel-port IRQ availability affects SMBus Alert delivery. Because this is bit-banged through external wiring, electrical inversion and init bits must match the selected adapter type or the bus can be held in the wrong state.

## Test/Build Signals
Build with parport, I2C, bit-bang, and SMBus alert support. Runtime signals include successful attach to selected parport indices, `i2c_bit_add_bus()` success, visible I2C adapter registration, basic scan/read/write over each wiring type, slower operation when SCL cannot be read, SMBus Alert IRQ callback for type 4, and clean detach without leaked list entries or claimed parport devices.
