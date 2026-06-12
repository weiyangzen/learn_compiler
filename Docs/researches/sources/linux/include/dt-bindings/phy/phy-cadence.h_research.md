# Research: sources/linux/include/dt-bindings/phy/phy-cadence.h

## Purpose
Defines Cadence SERDES spread-spectrum and reference-clock selector constants.

## Important APIs/Data Structures
The file exposes SSC mode values for none, external, and internal SSC, plus Torrent and Sierra reference-clock/PLL selector IDs.

## Control Flow
Device-tree properties use these IDs; Cadence Torrent/Sierra PHY drivers map them to PLL and reference-clock configuration.

## Dependencies
Self-contained; tied to Cadence SERDES hardware configuration encodings.

## Integration Points
Integrated by SoC PHY nodes using Cadence Torrent or Sierra SERDES instances.

## Risks
SSC and PLL source selections affect compliance and link training. Selecting a source not physically wired or supported by the instance can prevent PLL lock.

## Test/Build Signals
Signals include dtbs_check, PHY initialization, PLL lock, and stable high-speed links under the configured SSC/reference-clock mode.
