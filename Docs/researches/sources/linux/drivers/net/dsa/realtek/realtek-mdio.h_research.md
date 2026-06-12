# Research: sources/linux/drivers/net/dsa/realtek/realtek-mdio.h

## Purpose
This header exposes the Realtek MDIO transport registration and lifecycle helpers, with compile-time stubs when MDIO transport support is disabled.

## Important APIs/Data Structures
- `realtek_mdio_driver_register()` wraps `mdio_driver_register()` when enabled.
- `realtek_mdio_driver_unregister()` wraps `mdio_driver_unregister()` when enabled.
- `realtek_mdio_probe()`, `realtek_mdio_remove()`, and `realtek_mdio_shutdown()` are declared for enabled builds.
- Disabled builds provide no-op registration/unregistration, `-ENOENT` probe, and empty remove/shutdown stubs.

## Control Flow
The preprocessor selects the enabled or disabled interface based on `IS_ENABLED(CONFIG_NET_DSA_REALTEK_MDIO)`. This lets chip subdrivers compile code paths that reference MDIO helpers even when the MDIO transport is absent.

## Dependencies
- `CONFIG_NET_DSA_REALTEK_MDIO` from Realtek Kconfig.
- Kernel `struct mdio_driver` and `struct mdio_device` declarations from MDIO headers included by callers.
- Real implementation in `realtek-mdio.c` for enabled builds.

## Integration Points
- Chip drivers can use this header to register MDIO variants conditionally.
- The Makefile includes `realtek-mdio.o` under the same config symbol, keeping declarations and implementation aligned.
- Stubs integrate with multi-interface chip drivers that support both SMI and MDIO.

## Risks
- Disabled registration returns success, so callers must understand that no MDIO driver was actually registered in that configuration.
- Prototype drift between stubs, declarations, and implementation would cause build failures in only some configurations.
- The header relies on callers having the correct MDIO type declarations in scope.

## Test/Build Signals
- MDIO-enabled builds should link against exported functions from `realtek-mdio.c`.
- MDIO-disabled builds should still compile chip code using the stubs.
- Runtime signal: in disabled builds, MDIO probe paths should not bind and the stub probe returns `-ENOENT`.
