# Research: sources/linux/drivers/media/usb/hdpvr/hdpvr-i2c.c

## Purpose
Implements the optional HD PVR I2C adapter used mainly to expose the device's IR receiver/transmitter through `ir-kbd-i2c`.

## Important APIs/Data Structures
- `hdpvr_register_ir_i2c()` creates an `ir_z8f0811_hdpvr` I2C client with `IR_i2c_init_data`.
- `hdpvr_i2c_read()` and `hdpvr_i2c_write()` translate I2C messages into vendor USB control transfers.
- `hdpvr_transfer()` is the `master_xfer` implementation.
- `hdpvr_algo`, `hdpvr_quirks`, and `hdpvr_i2c_adapter_template` describe adapter capabilities and limitations.

## Control Flow
The adapter is activated by `hdpvr_register_i2c_adapter()`, which first sends a few IR wake/config writes and then registers a copied adapter template. I2C transfers are serialized by `dev->i2c_mutex`, support single read/write messages or combined write-then-read, and use `dev->i2c_buf` as the USB transfer staging area.

## Dependencies
Compiled only under `CONFIG_I2C`. Uses Linux I2C core, USB control messaging, media IR helpers, and `hdpvr_device` fields from `hdpvr.h`.

## Integration Points
`hdpvr-core.c` calls `hdpvr_register_i2c_adapter()` and `hdpvr_register_ir_i2c()` during probe and removes the adapter during disconnect/release.

## Risks
The transfer logic assumes at least one message and treats any multi-message transaction as write-then-read, relying on adapter quirks to constrain callers. USB status reads validate only a short status response. `hdpvr_activate_ir()` ignores individual read/write errors.

## Test/Build Signals
With `CONFIG_I2C=y/m`, the driver should register a `Hauppauge HD PVR I2C` adapter and an IR client. Transfer tests should exercise reads, writes, combined transactions, oversized-length rejection, and adapter removal on disconnect.
