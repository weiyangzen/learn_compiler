# Research: sources/linux/drivers/net/ethernet/ibm/emac/Kconfig

## Purpose

This Kconfig file defines configuration options for the IBM EMAC Ethernet driver family used on PowerPC 4xx-style systems and the Axon southbridge. It exposes the main driver plus buffer sizing, NAPI polling weight, RX copy threshold, debugging, and platform-selected feature symbols.

## Important APIs/Data Structures

- `config IBM_EMAC` enables the driver, depends on `PPC_DCR`, and selects `CRC32` and `PHYLIB`.
- User-tunable integer options are `IBM_EMAC_RXB`, `IBM_EMAC_TXB`, `IBM_EMAC_POLL_WEIGHT`, and `IBM_EMAC_RX_COPY_THRESHOLD`.
- `IBM_EMAC_DEBUG` enables driver debugging.
- Platform-selected booleans include `IBM_EMAC_ZMII`, `IBM_EMAC_RGMII`, `IBM_EMAC_TAH`, `IBM_EMAC_EMAC4`, `IBM_EMAC_NO_FLOW_CTRL`, `IBM_EMAC_MAL_CLR_ICINTSTAT`, and `IBM_EMAC_MAL_COMMON_ERR`.

## Control Flow

When `IBM_EMAC` is enabled, the menu exposes queue/buffer tuning and debug options. The lower feature symbols are not prompted; processor or platform Kconfig code is expected to select them to match available PHY bridge blocks and MAL/EMAC hardware variants. The selected symbols later control which objects are linked and which conditional code compiles.

## Dependencies

This file depends on `PPC_DCR` because the driver targets DCR-based embedded PowerPC hardware. It selects `CRC32` and `PHYLIB`, making checksum helpers and the PHY library available to the driver. Feature booleans depend on platform Kconfig selections outside this file.

## Integration Points

The parent IBM Kconfig sources this file inside the IBM vendor menu. `sources/linux/drivers/net/ethernet/ibm/emac/Makefile` consumes `CONFIG_IBM_EMAC`, `CONFIG_IBM_EMAC_ZMII`, `CONFIG_IBM_EMAC_RGMII`, and `CONFIG_IBM_EMAC_TAH` to decide module composition. Other EMAC source files consume the sizing and feature symbols as compile-time constants.

## Risks

The hidden feature options must be selected correctly by platforms; enabling the core driver without the right bridge feature can omit required support code. Buffer count and polling-weight defaults affect memory use and RX/TX behavior. Because the tuning options are integers without local range constraints, invalid values may need to be handled by the driver code.

## Test/Build Signals

Configuration signals include `CONFIG_IBM_EMAC=m/y` with `CONFIG_CRC32` and `CONFIG_PHYLIB` selected. Build signals are the EMAC Makefile producing `ibm_emac.o` with optional `zmii.o`, `rgmii.o`, or `tah.o` linked according to selected platform features.
