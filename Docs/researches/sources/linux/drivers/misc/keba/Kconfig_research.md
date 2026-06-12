# Research: sources/linux/drivers/misc/keba/Kconfig

## Purpose

This Kconfig fragment declares the KEBA misc-driver configuration options for the CP500 system FPGA driver and the LAN9252 configuration helper used on CP500 devices.

## Important APIs/Data Structures

- `config KEBA_CP500` defines a tristate option for CP500 system FPGA support.
- `config KEBA_LAN9252` defines a tristate option for the LAN9252 configuration driver.
- `KEBA_CP500` selects `AUXILIARY_BUS`, which matches the CP500 driver's auxiliary-device enumeration model.
- Dependencies require PCI and I2C for CP500, SPI for LAN9252, and allow architecture-independent compile coverage through `COMPILE_TEST`.

## Control Flow

- Kconfig selection determines whether `cp500.o` and `lan9252.o` are built by the sibling Makefile.
- Enabling CP500 also ensures auxiliary bus support is present for child devices registered by `cp500.c`.
- Enabling LAN9252 is normally tied to `KEBA_CP500`, but `COMPILE_TEST` allows build testing without CP500 runtime support.

## Dependencies

- Depends on architecture support `X86_64 || ARM64 || COMPILE_TEST` for the PCI FPGA driver.
- Depends on `PCI`, `I2C`, `SPI`, and selected `AUXILIARY_BUS` infrastructure.
- The help text documents expected module names: `cp500` and `lan9252`.

## Integration Points

- Kernel configuration menus expose these options under the misc drivers area that sources this Kconfig file.
- The Makefile consumes `CONFIG_KEBA_CP500` and `CONFIG_KEBA_LAN9252`.
- Downstream auxiliary drivers for KEBA SPI/I2C/fan/battery/UART devices depend on CP500 creating devices, even though those options are not declared here.

## Risks

- Missing dependencies here would produce link or probe failures because `cp500.c` uses PCI, I2C board info, NVMEM, SPI board info, and auxiliary bus APIs.
- `KEBA_LAN9252` can be compile-tested without CP500, so code must not assume CP500-created SPI devices at build time.
- Overly narrow architecture dependencies could prevent valid non-x86/non-arm64 compile testing.

## Test/Build Signals

- `CONFIG_KEBA_CP500=m` should build a `cp500` module and select auxiliary bus support.
- `CONFIG_KEBA_LAN9252=m` should build a `lan9252` module when SPI support is enabled.
- `COMPILE_TEST=y` should permit build coverage outside the normal target architectures.
