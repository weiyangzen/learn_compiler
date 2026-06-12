# Research: sources/linux/include/dt-bindings/display/tda998x.h

## Purpose
Defines audio input type constants for the NXP TDA998x HDMI transmitter binding.

## Important APIs/Data Structures
Exports `TDA998x_SPDIF` and `TDA998x_I2S` values for properties that select the transmitter audio input path.

## Control Flow
No code runs in this header. Device tree selects one of the constants, and the TDA998x driver configures its audio path accordingly.

## Dependencies
No includes. It depends on the TDA998x binding and driver treating these values as the accepted audio-source enum.

## Integration Points
Used by board DTS files for TDA998x HDMI nodes where the board wiring determines whether SPDIF or I2S feeds the transmitter.

## Risks
The macro name uses mixed case, so typos are easy. Selecting the wrong value can leave HDMI video working while audio is silent or routed incorrectly.

## Test/Build Signals
Build signals are DTS preprocessing success. Runtime signals are HDMI audio setup success and driver behavior when parsing the configured audio input value.
