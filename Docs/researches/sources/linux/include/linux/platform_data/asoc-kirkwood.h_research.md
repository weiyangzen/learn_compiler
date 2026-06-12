# Research: sources/linux/include/linux/platform_data/asoc-kirkwood.h

## Purpose
Provides minimal Kirkwood ASoC platform data.

## Important APIs/Data Structures
`struct kirkwood_asoc_platform_data` contains a single `int burst` field.

## Control Flow
Board setup passes the struct to the Kirkwood audio driver, which can use `burst` to tune transfer behavior.

## Dependencies
No external includes or type dependencies beyond `int`.

## Integration Points
Used by Kirkwood ASoC platform/machine integration for legacy platform-device configuration.

## Risks
The header does not document allowed `burst` values, so producer and consumer must agree out of band.

## Test/Build Signals
Build Kirkwood ASoC users and validate audio playback/capture with the configured burst setting.
