# Research: sources/linux/include/dt-bindings/clock/ti-dra7-atl.h

## Purpose
Defines word-select input indices for the TI DRA7 ATL (Audio Tracking Logic) clock binding. The constants identify McASP frame-sync, xref, and oscillator sources used by ATL clock outputs.

## Important APIs/Data Structures
Exports `DRA7_ATL_WS_*` constants such as `DRA7_ATL_WS_MCASP1_FSR`, `DRA7_ATL_WS_MCASP*_FSX`, `DRA7_ATL_WS_MCASP8_AHCLKX`, `DRA7_ATL_WS_XREF_CLK*`, and `DRA7_ATL_WS_OSC1_X1`.

## Control Flow
The header has no executable control flow. DTS includes these IDs in ATL configuration, and the DRA7 ATL driver uses the value to select a hardware word-select source.

## Dependencies
No includes. The semantic dependency is the DRA7 ATL hardware mux table and its clock provider binding.

## Integration Points
Used by DRA7 audio-related device trees and ATL clock consumers to describe which external or McASP signal drives an ATL channel.

## Risks
The values are small ordinal mux indices; choosing the wrong constant can produce an audio clock that is valid but synchronized to the wrong source. Renumbering breaks DTB compatibility with the driver.

## Test/Build Signals
Build signals are DTS preprocessing success. Runtime signals are stable audio clock generation and failures in audio paths that depend on ATL word-select tracking.
