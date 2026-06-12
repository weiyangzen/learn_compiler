# Research: sources/linux/include/dt-bindings/net/qca-ar803x.h

## Purpose
Defines output-strength constants for Qualcomm Atheros AR803x PHY bindings.

## Important APIs/Data Structures
The API consists of full, half, and quarter strength selectors.

## Control Flow
DTS chooses a drive-strength setting; the AR803x PHY driver converts it to the PHY pad/clock output configuration.

## Dependencies
Self-contained; values represent AR803x drive-strength encodings.

## Integration Points
Used by AR803x Ethernet PHY nodes, commonly for clock or pad signal-strength tuning.

## Risks
The constants are qualitative hardware settings. Over- or under-driving board traces can cause marginal link stability even when DT compiles.

## Test/Build Signals
Signals include successful PHY configuration and stable Ethernet operation without signal-integrity related link flaps.
