# Research: sources/linux/drivers/media/pci/bt8xx/bttv-i2c.c

## Purpose
Provides I2C support for bttv cards, using either Bt878 hardware I2C transactions or Bt848-style software bit-banging over the `BT848_I2C` register.

## Important APIs/Data Structures
Module parameters `i2c_debug`, `i2c_hw`, `i2c_scan`, and `i2c_udelay` control adapter behavior. `bttv_i2c_algo_bit_template` defines bit-bang callbacks. `bttv_algo` defines the hardware `master_xfer` path. Public helpers are `init_bttv_i2c()`, `fini_bttv_i2c()`, `bttv_I2CRead()`, `bttv_I2CWrite()`, and `bttv_readee()`.

## Control Flow
`init_bttv_i2c()` names and configures the adapter, chooses hardware or software mode, sets adapter parent/data, initializes idle SCL/SDA for bit-bang mode, registers the bus, and optionally scans known addresses. Hardware transfers clear pending I2C status, issue Bt878 command words for each message byte, then wait on `btv->i2c_queue` until `bttv_irq()` records `BT848_INT_I2CDONE`. Software transfers use the kernel `i2c-algo-bit` callbacks to toggle `BT848_I2C` bits.

## Dependencies
Depends on Linux I2C core, `i2c-algo-bit`, wait queues, jiffies timeouts, `tveeprom_read()`, Bt848 interrupt and I2C register definitions, and the core interrupt handler in `bttv-driver.c` for hardware transfer completion.

## Integration Points
The core probe calls `init_bttv_i2c()` before card-specific second-stage setup and tuner initialization. V4L2 subdevices, tuners, EEPROM detection, and I2C IR receivers use the registered adapter. `bttv_I2CRead()` and `bttv_I2CWrite()` are card-detection convenience wrappers over `i2c_master_recv()` and `i2c_master_send()`.

## Risks
Hardware I2C relies on IRQ delivery; if interrupts are masked or `i2c_done` is stale, transfers time out or misreport ACK state. `i2c_udelay` below 5 is clamped, but high bus speed or wrong hardware-mode forcing can break marginal boards. The scan path probes all addresses in `i2c_devs` and may disturb fragile devices. The shared `btv->i2c_client.addr` helper pattern is not reentrant.

## Test/Build Signals
Build requires I2C, I2C bit-bang, V4L2 common, and tveeprom support. Runtime signals include successful adapter registration named `bt<id> #<nr> [hw|sw]`, EEPROM/tuner detection, optional scan output, working I2C IR probing, and no repeated `read_dst`/subdevice probe failures caused by adapter errors.
