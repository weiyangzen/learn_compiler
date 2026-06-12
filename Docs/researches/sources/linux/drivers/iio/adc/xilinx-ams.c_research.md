# Research: sources/linux/drivers/iio/adc/xilinx-ams.c

## Purpose

This file implements the Xilinx ZynqMP AMS IIO driver. It exposes PS, PL, and AMS control monitor channels for voltage and temperature measurements, including threshold events for alarm-capable channels.

## Important APIs/Data Structures

- `struct ams` stores the shared AMS base, optional PS and PL sysmon bases, clock, mutex, interrupt spinlock, enabled alarm mask, currently masked level alarms, interrupt mask, and delayed unmask work.
- `ams_ps_channels[]`, `ams_pl_channels[]`, and `ams_ctrl_channels[]` provide channel templates; firmware parsing composes the final IIO channel table.
- `iio_ams_info` implements labels, raw/scale/offset reads, event enable state, and event threshold value access.
- Alarm helpers map scan indices to hardware threshold registers and interrupt bits.

## Control Flow

Probe allocates the IIO device, maps the top-level AMS base, enables the clock, prepares delayed work, parses firmware to discover PS/PL/control submodules and external PL channels, initializes the device, enables continuous channel sequencing, requests the IRQ, and registers IIO. Raw reads take the mutex and either read PS/PL data registers directly or temporarily switch the PS sequencer for AMS control VCC channels before restoring continuous sequencing. Event configuration updates per-module alarm masks and the top-level interrupt mask. The IRQ masks active level-sensitive alarms, pushes IIO events, and schedules delayed polling to unmask alarms after the hardware condition clears.

## Dependencies

The driver uses platform resources, fwnode APIs, MMIO, clocks, delayed work, spinlocks, mutexes, read-poll timeouts, and IIO event/sysfs helpers.

## Integration Points

The OF compatible is `xlnx,zynqmp-ams`, with child nodes for `xlnx,zynqmp-ams-ps`, `xlnx,zynqmp-ams-pl`, and nested PL external channels. Userspace integrates through IIO labels, raw readings, scale/offset values, and threshold event controls.

## Risks

Firmware topology determines the channel table, so missing or malformed child nodes can remove whole channel groups. Alarm mapping is scan-index based and differs between PS and PL halves. Level-sensitive alarms require delayed masking logic; incorrect mask handling can cause interrupt storms or lost threshold events. Control VCC reads temporarily reprogram the PS sequencer and must restore normal scanning.

## Test/Build Signals

Build signal is the `xilinx-ams` platform driver and OF table. Runtime signals include successful PS ready polling, nonzero parsed channel count, readable labels and raw values, threshold register defaults at min/max, IRQ-driven IIO events, and clock-only suspend/resume.
