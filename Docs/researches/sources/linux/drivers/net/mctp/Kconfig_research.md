# Research: sources/linux/drivers/net/mctp/Kconfig

## Purpose

`drivers/net/mctp/Kconfig` defines configuration options for MCTP transport device drivers. It is included only when the top-level `MCTP` option is enabled and exposes serial, SMBus/I2C, I3C, USB, and KUnit test configuration entries.

## Important APIs/data structures

- Menu gate: `if MCTP` wraps all options in `menu "MCTP Device Drivers"`.
- `CONFIG_MCTP_SERIAL`: tristate serial line-discipline transport, depends on `TTY`, selects `CRC_CCITT`.
- `CONFIG_MCTP_SERIAL_TEST`: bool KUnit tests for the serial transport, depends on built-in serial transport and built-in KUnit, defaults to `KUNIT_ALL_TESTS`.
- `CONFIG_MCTP_TRANSPORT_I2C`: tristate SMBus/I2C transport, depends on `I2C`, `I2C_SLAVE`, and the `I2C_MUX || !I2C_MUX` module-compatibility pattern, selects `MCTP_FLOWS`.
- `CONFIG_MCTP_TRANSPORT_I3C`: tristate I3C transport, depends on `I3C`.
- `CONFIG_MCTP_TRANSPORT_USB`: tristate USB transport, depends on `USB`.

## Control flow

Kconfig evaluation presents the MCTP device-driver submenu only when MCTP core support is enabled. Each selected tristate symbol controls whether a corresponding object is built in, built as a module, or omitted. The serial test option is bool-only and is available when serial transport and KUnit are built in.

## Dependencies

The options depend on subsystem symbols rather than source-level includes: TTY for serial line discipline, CRC_CCITT for serial checksums, I2C/I2C_SLAVE/I2C_MUX for SMBus/I2C transport, I3C for I3C transport, USB for USB transport, KUnit for tests, and `MCTP_FLOWS` for I2C flow handling.

## Integration points

- The symbols map directly to object selection in `drivers/net/mctp/Makefile`.
- Help text identifies the DMTF transport binding specs: DSP0253 for serial, DSP0237 for SMBus/I2C, DSP0233 for I3C, and DSP0283 for USB.
- The generated modules are named `mctp-serial`, `mctp-i2c`, `mctp-i3c`, and `mctp-usb` by the Makefile.

## Risks

- `MCTP_SERIAL_TEST` requires `MCTP_SERIAL=y`; module builds of the serial driver do not enable this test option.
- The I2C mux dependency pattern is subtle: it permits builds when I2C mux is absent or compatible, but avoids built-in/module dependency inversion.
- Selecting `MCTP_FLOWS` from I2C creates a hidden dependency that must remain valid for the transport implementation.

## Test/build signals

- Kconfig coverage should verify each transport can be built as `y`, `m`, or `n` where dependencies allow.
- `KUNIT_ALL_TESTS=y` should default-enable `MCTP_SERIAL_TEST` only when its dependencies are satisfied.
- Build checks should confirm selected symbols produce the expected object files through the Makefile and that disabled `MCTP` hides the whole menu.
