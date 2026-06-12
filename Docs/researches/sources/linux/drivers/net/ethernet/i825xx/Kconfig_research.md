# Research: sources/linux/drivers/net/ethernet/i825xx/Kconfig

## Purpose
This Kconfig file defines the configuration menu and build-time selection options for Intel 82586/82593/82596 Ethernet-family drivers in this directory.

## Important APIs and Data Structures
The parent symbol `NET_VENDOR_I825XX` is a boolean vendor menu gated by `NET_VENDOR_INTEL`. Device-specific symbols are `ARM_ETHER1`, `BVME6000_NET`, `LASI_82596`, `MVME16x_NET`, `SNI_82596`, and `SUN3_82586`. Each symbol carries architecture/platform dependencies and help text.

## Control Flow
Kconfig presents the vendor menu when Intel vendor drivers are enabled. If `NET_VENDOR_I825XX` is selected, the specific platform drivers become visible only when their architecture dependencies are met. Tristate symbols can be built-in or modules, while `SUN3_82586` is boolean.

## Dependencies
The file depends on top-level networking vendor configuration and architecture symbols such as `ARM`, `ARCH_ACORN`, `BVME6000`, `GSC`, `MVME16x`, `SNI_RM`, and `SUN3`.

## Integration Points
The sibling Makefile maps each config symbol to the corresponding object file. The symbols also control conditional compilation in `82596.c`, which can support MVME16x and BVME6000 from one source.

## Risks
Incorrect dependencies can expose drivers on unsupported architectures or hide them from valid platforms. Because several drivers are legacy and architecture-specific, build coverage may be sparse. The parent menu defaults to `y`, but selecting it alone does not build a driver.

## Test/Build Signals
Build signals are visible through `make menuconfig` or Kconfig resolution for supported architectures. Object selection should match the Makefile mappings, and all enabled combinations should compile without missing architecture headers.
