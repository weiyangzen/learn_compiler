# Research: sources/linux/samples/coresight/coresight-cfg-sample.c

## Purpose

CoreSight syscfg sample module that loads an alternate AutoFDO configuration using a strobing feature reference and preset parameter sets.

## Important APIs and Data Structures

Defines `struct cscfg_config_desc afdo2`, preset arrays, feature/config pointer arrays, `struct cscfg_load_owner_info`, and calls `cscfg_load_config_sets()` / `cscfg_unload_config_sets()`.

## Control Flow

Init passes the sample config array and empty feature list to the CoreSight syscfg loader under this module owner. Exit unloads all config sets associated with that owner.

## Dependencies

Depends on CoreSight syscfg headers from `drivers/hwtracing/coresight`, module ownership, and an existing `strobing` feature understood by the syscfg subsystem.

## Integration Points

The Makefile includes the CoreSight driver header directory and builds the module when `CONFIG_SAMPLE_CORESIGHT_SYSCFG` is enabled; once loaded, the `autofdo2` config becomes available to CoreSight syscfg users.

## Risks

The config references feature names by string, so missing or renamed features break usefulness; preset parameter order must match the referenced feature; unload must use the same owner info to avoid stale registrations.

## Test and Build Signals

Build with `CONFIG_SAMPLE_CORESIGHT_SYSCFG`. Runtime signals are successful module insertion, visible `autofdo2` config in CoreSight syscfg interfaces, selectable presets, and clean unload.
