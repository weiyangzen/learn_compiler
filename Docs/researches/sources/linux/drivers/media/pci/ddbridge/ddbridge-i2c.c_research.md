# Research: sources/linux/drivers/media/pci/ddbridge/ddbridge-i2c.c

## Purpose
`ddbridge-i2c.c` implements the DDBridge hardware I2C master adapter layer. It exposes each enabled bridge I2C controller as a Linux `i2c_adapter`, using register-backed command buffers and interrupt completion.

## Important APIs/Data Structures
The main exported functions are `ddb_i2c_init(struct ddb *dev)` and `ddb_i2c_release(struct ddb *dev)`. Internals include `ddb_i2c_cmd`, `ddb_i2c_master_xfer`, `ddb_i2c_add`, `i2c_handler`, and the `ddb_i2c_algo` `struct i2c_algorithm`. Runtime state is held in `struct ddb_i2c`: register base, link number, write/read buffer offsets, buffer size, adapter object, and completion.

## Control Flow
`ddb_i2c_init` walks all links with valid `ddb_info`, skips links without I2C register maps, and creates adapters for each bit enabled in the board `i2c_mask`. For each controller it registers an IRQ callback through `ddb_irq_set`, writes timing and buffer addresses, initializes the completion, fills adapter metadata, and calls `i2c_add_adapter`. Transfers support single write, single read, and write-then-read transactions. `ddb_i2c_cmd` writes the command, waits up to one second for completion, checks error bits, and returns Linux error status.

## Dependencies
The file depends on Linux I2C, completion, PCI/device logging, and the DDBridge register and I/O helpers. It consumes `struct ddb_regmap` and interrupt registration from core.

## Integration Points
Port probing and frontend attach paths in `ddbridge-core.c` use these adapters for demodulator, tuner, CI, EEPROM, XO2, and temperature sensor access. The I2C IRQ base from board regmaps determines which interrupt slot completes each transfer.

## Risks
Only a limited set of I2C message patterns is accepted; complex SMBus-style transfers rely on `I2C_FUNC_SMBUS_EMUL` but still pass through this master implementation. Timeouts log extra interrupt state and may ACK bit 0, which can affect shared interrupt handling. Buffer size checks only cover the first write in two-message transfers indirectly for read length; callers must not exceed hardware limits. Partial adapter creation has manual unwind logic.

## Test/Build Signals
Build requires `CONFIG_I2C` and ddbridge core. Runtime signals include adapter names like `ddbridge_XX.L.I`, successful port probing over I2C, and absence of `I2C timeout` or `I2C bus error` logs during frontend attach.
