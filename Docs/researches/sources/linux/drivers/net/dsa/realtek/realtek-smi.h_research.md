# Research: sources/linux/drivers/net/dsa/realtek/realtek-smi.h

## Purpose
This header exposes the Realtek SMI transport registration and lifecycle helpers, with stubs for configurations where SMI support is disabled.

## Important APIs/Data Structures
- `realtek_smi_driver_register()` wraps `platform_driver_register()` when SMI is enabled.
- `realtek_smi_driver_unregister()` wraps `platform_driver_unregister()` when SMI is enabled.
- `realtek_smi_probe()`, `realtek_smi_remove()`, and `realtek_smi_shutdown()` are declared for enabled builds.
- Disabled builds provide no-op registration/unregistration, `-ENOENT` probe, and empty remove/shutdown stubs.

## Control Flow
Compile-time selection through `IS_ENABLED(CONFIG_NET_DSA_REALTEK_SMI)` chooses real platform-driver helpers or stubs. Runtime callers can use the same names across configurations, but disabled builds do not register a platform driver.

## Dependencies
- `CONFIG_NET_DSA_REALTEK_SMI` from Kconfig.
- Kernel platform driver and platform device types from caller-visible headers.
- Real implementation in `realtek-smi.c` for enabled builds.

## Integration Points
- Chip subdrivers supporting SMI include this header to register platform-driver variants.
- The Realtek Makefile includes `realtek-smi.o` under the same config symbol.
- Stubs allow chip code to compile in MDIO-only configurations.

## Risks
- Disabled registration returns success without registering anything, so callers must pair this with Kconfig availability.
- Type declarations must be available before including the header in C files.
- Any mismatch between stub signatures and real implementation can break only a subset of build configurations.

## Test/Build Signals
- SMI-enabled builds should link against the exported functions in `realtek-smi.c`.
- SMI-disabled builds should compile with stubs and should not bind SMI platform devices.
- Runtime signal: stub probe returns `-ENOENT` in disabled configurations.
