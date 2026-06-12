# Research: sources/linux/drivers/media/pci/cobalt/cobalt-i2c.c

## Purpose
Implements the Cobalt hardware I2C master adapters used to communicate with HDMI receiver/transmitter subdevices.

## Important APIs/Data Structures
Exports `cobalt_i2c_init` and `cobalt_i2c_exit`. `struct cobalt_i2c_regs` models the hardware core registers. The low-level helpers are `cobalt_tx_bytes`, `cobalt_rx_bytes`, `cobalt_stop`, and `cobalt_xfer`. `cobalt_algo` provides `master_xfer` and `functionality` callbacks for Linux I2C.

## Control Flow
Initialization disables and resets each I2C core, waits for transfer-in-progress to clear, programs the 400 kHz prescaler based on `ALT_CPU_FREQ`, enables the core, initializes each `i2c_adapter`, and registers it. Transfers optionally send a start/address byte with retries, perform read or write byte loops, generate stop on final message, and synthesize a stop on error.

## Dependencies
Depends on Cobalt BAR1 register offsets, Linux I2C adapter APIs, jiffies timeouts, and `cobalt_ignore_err` from `cobalt-driver.c`.

## Integration Points
`cobalt-driver.c` initializes adapters before creating ADV subdevices. `cobalt_subdevs_init` and `cobalt_subdevs_hsma_init` attach ADV7604/ADV7842/ADV7511 clients to these buses.

## Risks
`cobalt_i2c_exit` unregisters all adapters regardless of whether `cobalt_ignore_err` marked some parents NULL; this should be checked against partial initialization. The custom stop workaround sends start, zero byte, and stop, which may disturb devices if used after some errors. Adapter timeout depends on `adap->timeout`, which is not explicitly set here.

## Test/Build Signals
Build requires I2C core support. Runtime signals include five registered bus logs, successful ADV client probing, I2C transfer retries on NACK, and timeout/error behavior when devices are absent.
