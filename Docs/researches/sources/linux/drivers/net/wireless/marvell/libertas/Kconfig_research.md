# Research: sources/linux/drivers/net/wireless/marvell/libertas/Kconfig

## Purpose
This Kconfig file defines the Marvell Libertas driver family options. It separates the common Libertas core from USB, SDIO, and SPI transports, and exposes optional debug and mesh support.

## Important APIs/Data Structures
Key symbols are `LIBERTAS`, `LIBERTAS_USB`, `LIBERTAS_SDIO`, `LIBERTAS_SPI`, `LIBERTAS_DEBUG`, and `LIBERTAS_MESH`. `LIBERTAS` is a tristate core depending on at least one of USB, MMC, or SPI and on `CFG80211`; it selects `FW_LOADER`.

## Control Flow
Kconfig exposes transport options only when their bus and core dependencies are satisfiable. `LIBERTAS_USB` depends on `LIBERTAS && USB`, `LIBERTAS_SDIO` depends on `LIBERTAS && MMC`, and `LIBERTAS_SPI` depends on `LIBERTAS && SPI`. Debug and mesh are boolean feature toggles layered on top of the core.

## Dependencies
The configuration depends on cfg80211, firmware loader, and bus subsystems for USB, MMC, and SPI. Mesh and debug depend only on the Libertas core symbol.

## Integration Points
The Libertas Makefile consumes these symbols to include common objects, mesh support, and transport modules. Source files also use `CONFIG_LIBERTAS_DEBUG` and `CONFIG_LIBERTAS_MESH` to compile debug logging and mesh-specific code.

## Risks
The core can be enabled when any supported bus exists, but a functional device still requires a matching transport symbol. Enabling mesh changes both build contents and cfg80211 interface mode behavior. Debug enables broad logging macros and can affect performance or log volume.

## Test/Build Signals
Kconfig tests should verify each transport prompt appears only with its bus dependency. Build tests should cover core-only common object compilation, each transport as module, mesh-enabled builds adding `mesh.o`, and debug-enabled builds compiling the expanded debug macros.
