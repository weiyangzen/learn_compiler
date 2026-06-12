# Research: sources/linux/drivers/hwmon/stts751.c

## Purpose

This file implements an I2C hwmon driver for ST STTS751 temperature sensors. It exposes current temperature, min/max event limits and alarms, critical temperature and hysteresis, critical alarm, and update interval.

## Important APIs and Data Structures

`struct stts751_priv` stores the client, lock, conversion interval index, resolution, configured limits, cached current temperature, alert state, notification flags, and config byte. Conversion helpers translate the 16-bit STTS751 format in 0.125 C units to millidegrees and back. Alert handling tracks max/min/thermal trip bits while compensating for status bits that clear on read.

## Control Flow

Detection scans STTS751 addresses, verifies manufacturer/product IDs, lower-register reserved bits, and SMBus timeout register shape. Probe allocates state, optionally writes the `smbus-timeout-disable` property, checks revision, reads initial config and limits, clears STOP and event-disable bits, and registers hwmon groups. Reads update the cached temperature and alert state based on the configured interval. SMBus alert callbacks immediately update alert state, notify the affected sysfs alarm files, and emit a uevent.

## Dependencies

The driver depends on I2C SMBus byte transactions, SMBus alert support, hwmon-sysfs, device properties, jiffies, mutexes, sysfs notification, and `find_closest_descending()`.

## Integration Points

I2C class scanning uses addresses for STTS751-0 and STTS751-1. OF compatible is `st,stts751`. The `alert` callback integrates with SMBus Alert, while sysfs polling is unblocked through `sysfs_notify()`.

## Risks

Status bits are read-to-clear despite datasheet expectations, so alarm caching is subtle and depends on conversion timing. Alert read failures force both min and max alarms to true. Changing update interval must coordinate resolution and rate order to avoid invalid hardware configurations. The driver logs untested revisions but still proceeds.

## Test and Build Signals

Build requires I2C, hwmon, interrupts/alert infrastructure, and sysfs. Tests should cover detect rejection cases, revision read failure, timeout property writes, temperature double-read consistency, interval-to-resolution changes, min/max clamping against each other, critical hysteresis math, alert caching, sysfs notifications, and SMBus error paths.
