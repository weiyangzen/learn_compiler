# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwxlgmac2.h

## Purpose
This header defines the small set of XLGMAC-specific register fields that differ from XGMAC2, primarily speed selection values and the RX queue enable control register offset.

## Important APIs/Data Structures
- `XLGMAC_CONFIG_SS` and related speed values encode 1G, 2.5G, 10G, 25G, 40G, 50G, and 100G link speeds.
- `XLGMAC_RXQ_ENABLE_CTRL0` identifies the XLGMAC RX queue enable register used instead of XGMAC's `XGMAC_RXQ_CTRL0`.

## Control Flow
This file has no executable control flow. `dwxgmac2_core.c` consumes these macros in XLGMAC setup and RX queue enable callbacks.

## Dependencies
- Relies on kernel `GENMASK` macros from included build context.
- Used together with `dwxgmac2.h`, because most XLGMAC behavior reuses XGMAC constants and helper functions.

## Integration Points
- `dwxlgmac2_setup()` maps link capability speed fields to these speed encodings.
- `dwxlgmac2_rx_queue_enable()` writes XLGMAC's RX queue enable register while preserving XGMAC queue enable bit layout.
- `hwif.c` selects XLGMAC ops when the XGMAC core type has the XLGMAC device ID.

## Risks
- Wrong speed encodings would make phylink speed changes program invalid MAC configuration.
- The RX queue enable offset is the main behavioral divergence; accidentally using the XGMAC offset on XLGMAC can break receive queue activation.

## Test/Build Signals
- XLGMAC-enabled builds should compile `dwxgmac2_core.c` with this header.
- Runtime validation requires link bring-up at supported XLGMAC speeds and receive traffic on configured queues.
