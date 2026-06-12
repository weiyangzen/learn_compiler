# Research: sources/linux/include/drm/display/drm_scdc.h

## Purpose
This header defines HDMI Status and Control Data Channel register offsets and bit fields. SCDC is used mainly for HDMI 2.0 scrambling, high TMDS clock ratio, status updates, channel lock, error detection, and sink identification.

## Important APIs/data structures
- Version/register offsets include `SCDC_SINK_VERSION`, `SCDC_SOURCE_VERSION`, update registers, TMDS config, scrambler status, config, status flags, error counters, test config, manufacturer OUI, device ID, hardware/software revision, and manufacturer-specific data.
- Bit fields define read-request/status/CED updates, TMDS bit-clock ratio by 40 or 10, scrambling enable/status, read-request enable, per-channel lock, clock detect, channel-valid flags, test read-request fields, and hardware revision extraction macros.

## Control flow
This header has no executable code. HDMI drivers use these constants through I2C/DDC SCDC read/write helpers to enable scrambling and 1/40 TMDS ratio for high-rate modes, query lock/status, inspect error counters, and read sink identity data.

## Dependencies
The header has no includes and only defines preprocessor constants/macros. Consumers provide integer types and I2C access helpers separately.

## Integration points
It integrates with HDMI 2.0 mode setup, SCDC helper functions, DW HDMI high-TMDS helpers, and connector/sink status handling. Error-detection and status flags may feed debug or link-quality diagnostics.

## Risks
Wrong SCDC bit programming can prevent HDMI 2.0 modes from locking. Read-request behavior depends on sink support and interrupt wiring. Error counter validity depends on `SCDC_CHANNEL_VALID`. The header only defines raw offsets; helper code must enforce DDC/SCDC transaction rules.

## Test/build signals
Build signals are successful compilation of HDMI SCDC users. Runtime signals include scrambling status matching requested state, high-TMDS clock ratio set for >340 MHz style modes, channel lock flags asserted, and meaningful error/status reads from capable sinks.
