# Research: sources/linux/drivers/media/usb/pvrusb2/pvrusb2-i2c-core.c

## Purpose

`pvrusb2-i2c-core.c` implements a Linux I2C adapter backed by pvrusb2 FX2 firmware commands. It lets V4L2 subdevice drivers communicate with tuner, decoder, audio, EEPROM, and IR chips through the USB device. It also installs model-specific I2C hooks for IR emulation, cx25840 probe protection, wm8775 probe handling, address blackholing, optional bus scanning, and IR client registration.

## Important APIs and Data Structures

The key internal type is `pvr2_i2c_func`, stored in `hdw->i2c_func[128]`, which allows each 7-bit I2C address to route to a normal or special transfer function.

Low-level helpers are `pvr2_i2c_write`, `pvr2_i2c_read`, and `pvr2_i2c_basic_op`. Special handlers include `i2c_24xxx_ir`, `i2c_hack_wm8775`, `i2c_black_hole`, and `i2c_hack_cx25840`.

The adapter uses `pvr2_i2c_xfer` as `master_xfer` and reports `I2C_FUNC_SMBUS_EMUL | I2C_FUNC_I2C` functionality. Public lifecycle functions are `pvr2_i2c_core_init` and `pvr2_i2c_core_done`.

## Control Flow

I2C read/write helpers build FX2 command buffers under `ctl_lock`, call `pvr2_send_request`, validate FX2 status byte `8`, and copy read data from the shared command buffer.

`pvr2_i2c_xfer` accepts single-message reads/writes and two-message write-then-read transactions. Larger reads are chunked to fit the pvrusb2 command buffer. Unsupported multi-phase or conflicting-address transfers return `-ENOTSUPP` or `-EIO`.

Initialization fills all address handlers with the basic operation, overrides selected addresses based on device description and module parameters, configures and registers the Linux I2C adapter, probes for newer IR hardware when needed, optionally scans the bus, and registers IR I2C clients. Teardown unregisters the adapter if linked.

## Dependencies

The file depends on Linux I2C and module-parameter APIs, IR I2C media helpers, the private hardware structure, pvrusb2 debug tracing, FX2 command definitions, and device constants from `pvrusb2.h`.

## Integration Points

`pvrusb2-hdw.c` initializes this adapter after powering up the hardware and before loading V4L2 subdevice modules. V4L2 I2C subdevice creation uses `hdw->i2c_adap`. IR clients are explicitly instantiated through `i2c_new_client_device`.

## Risks

The adapter supports only a limited subset of I2C transaction shapes. Subdevice drivers requiring more complex transactions will fail. Command buffer size limits force read chunking and reject oversized write prefixes.

Special address hooks are hardware-specific and can change behavior significantly. The cx25840 hook can render the device useless if it detects a wedged chip. Module parameters can blackhole IR probing or trigger bus scans during initialization.

## Test and Build Signals

Build signals include compatibility with I2C adapter registration and IR media APIs. Runtime signals include successful `i2c_add_adapter`, V4L2 subdevice binding, successful reads/writes through FX2 status `8`, optional scan output, correct IR client creation for the active scheme, and clean `i2c_del_adapter` on disconnect.
