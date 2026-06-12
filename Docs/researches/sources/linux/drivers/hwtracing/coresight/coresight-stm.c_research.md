# Research: sources/linux/drivers/hwtracing/coresight/coresight-stm.c

## Purpose
Implements the CoreSight System Trace Macrocell source driver. It registers STM hardware both as a CoreSight software source and as a generic Linux STM device for stimulus-port packet writes.

## Important APIs/data structures
`struct stm_drvdata` holds programming base, stimulus channel space, clocks, CoreSight device, generic `stm_data`, trace ID, write width, port/hardware-event configuration, and channel guarantee bitmap. Important callbacks include `stm_enable()`, `stm_disable()`, `stm_trace_id()`, `stm_generic_packet()`, `stm_generic_link()`, `stm_generic_unlink()`, and `stm_generic_set_options()`.

## Control flow
Probe maps the programming resource and stimulus resource, determines fundamental write size and stimulus-port count, initializes default port data, registers the generic STM device, parses CoreSight platform data, registers a software-source CoreSight device, and allocates a system trace ID. Generic STM link operations enable or disable the CoreSight sysfs path. Packet writes validate mode and channel, compute the channel address plus packet/options offset, clamp write size to the supported access width, and emit data or flag packets.

## Dependencies
Depends on the generic STM framework, CoreSight sysfs path enablement, CoreSight trace ID allocation, AMBA/platform buses, OF/ACPI resource parsing, runtime PM, optional clocks, and `coresight-priv.h`.

## Integration points
Registers as `coresight-stm` AMBA and `coresight-stm-platform` platform drivers. It appears as a CoreSight source for sysfs-controlled paths and as an STM provider for clients that write software trace packets.

## Risks
`stm_enable()` only accepts `CS_MODE_SYSFS`, so perf-mode use is intentionally rejected here. Stimulus-area resource ordering differs between OF and ACPI and must match firmware bindings. Packet writes fail when CoreSight mode is disabled, and channel indices are bounded by `numsp`. The optional `boot_nr_channel` module parameter can override hardware-discovered port count.

## Test/build signals
Builds as the STM CoreSight driver. Runtime signals include successful STM and CoreSight registration, a valid trace ID, working `hwevent_*` and `port_*` sysfs attributes, and observable software trace packets through an enabled CoreSight path.
