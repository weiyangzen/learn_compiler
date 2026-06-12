# Research: sources/linux/include/linux/isapnp.h

## Purpose
This header provides ISA Plug and Play ID encoding macros, match table structures, low-level configuration APIs, procfs hooks, and compatibility lookup helpers.

## Important APIs and Data Structures
Macros include `ISAPNP_VENDOR()`, `ISAPNP_DEVICE()`, `ISAPNP_FUNCTION()`, `ISAPNP_CARD_ID()`, `ISAPNP_CARD_END()`, `ISAPNP_DEVICE_ID()`, `ISAPNP_DEVICE_SINGLE()`, and `ISAPNP_DEVICE_SINGLE_END()`. `struct isapnp_card_id` describes a card and up to eight logical devices. APIs include `isapnp_present()`, config begin/end, byte read/write, proc init/done, and `pnp_find_dev()`.

## Control Flow
Drivers encode vendor/device/function IDs in match tables. Low-level code enters configuration mode for a card/device, reads or writes configuration bytes, exits config mode, and optionally exposes procfs data.

## Dependencies
The header depends on errno, PNP core types, kernel-only mod device table definitions, `CONFIG_ISAPNP`, module state, and procfs.

## Integration Points
It integrates ISA PnP hardware discovery with the PNP subsystem, module aliases, and legacy configuration access.

## Risks
When ISAPNP is disabled, stubs report no hardware, return `-ENODEV`, or read `0xff`. ID encoding macros are bit-sensitive; wrong character/device inputs produce nonmatching IDs.

## Test/Build Signals
Builds should cover ISAPNP built-in, module, and disabled states. Runtime tests should verify ID table matching, configuration byte access, procfs hooks, and fallback stubs.
