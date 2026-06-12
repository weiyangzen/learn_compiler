# Research: sources/linux/drivers/soc/fsl/dpio/dpio.h

## Purpose
Declares the internal DPAA2 DPIO MC command API and DPIO configuration/attribute data types.

## Important APIs/Data Structures
Exports prototypes for `dpio_open()`, `dpio_close()`, `dpio_enable()`, `dpio_disable()`, `dpio_get_attributes()`, `dpio_set_stashing_destination()`, `dpio_get_api_version()`, and `dpio_reset()`. Defines `enum dpio_channel_mode`, `struct dpio_cfg`, and `struct dpio_attr`.

## Control Flow
No runtime flow. It provides type contracts between the DPIO command implementation and driver.

## Dependencies
Forward-declares `struct fsl_mc_io` and relies on standard integer types from includers.

## Integration Points
Included by `dpio.c`, `dpio-driver.c`, and DPIO service code for consistent DPIO object metadata.

## Risks
Struct fields mirror firmware concepts and driver expectations. Changing field meanings can break portal setup and notification-channel behavior.

## Test/Build Signals
Compile-time type checking across DPIO source files is the direct signal. Runtime DPIO probe validates `dpio_attr` interpretation.
