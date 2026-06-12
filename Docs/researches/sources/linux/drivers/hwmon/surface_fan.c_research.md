# Research: sources/linux/drivers/hwmon/surface_fan.c

## Purpose

This file implements a Microsoft Surface System Aggregator Module hwmon driver for fan RPM. It exposes one fan input from the SSAM fan target category.

## Important APIs and Data Structures

`SSAM_DEFINE_SYNC_REQUEST_CL_R(__ssam_fan_rpm_get, __le16, ...)` defines the synchronous request used to fetch fan speed. `surface_fan_hwmon_read()` obtains the `ssam_device` from drvdata, executes the request, converts the little-endian 16-bit response, and returns the RPM value.

## Control Flow

Probe registers a devm-managed hwmon device named `surface_fan` with one fan channel. All reads go directly to SSAM; there is no local cache or write path. The SSAM device driver binds asynchronously to the FAN/SAM match entry.

## Dependencies

The driver depends on the Surface Aggregator device framework, hwmon info API, endian helpers, and module SSAM driver registration.

## Integration Points

The match table uses `SSAM_SDEV(FAN, SAM, 0x01, 0x01)`. The hwmon interface exposes `fan1_input` read-only through the standard fan channel.

## Risks

The read callback does not check the sensor type or attribute because only one channel is declared; unexpected hwmon calls would still issue the SSAM request. No caching means frequent readers create frequent controller traffic. Any SSAM transport error is directly exposed to sysfs readers.

## Test and Build Signals

Build requires the Surface Aggregator device framework and hwmon. Tests should cover match-table binding, successful little-endian RPM conversion, SSAM request failure propagation, async probe behavior, and behavior under repeated polling.
