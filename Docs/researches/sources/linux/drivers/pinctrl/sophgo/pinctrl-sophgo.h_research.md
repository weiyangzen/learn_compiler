# Research: sources/linux/drivers/pinctrl/sophgo/pinctrl-sophgo.h

## Purpose

This header defines the common Sophgo pinctrl contract shared by all listed Sophgo implementations. It abstracts generic pin identity, SoC callback operations, voltage/electrical conversion hooks, SoC data bundles, and the common driver state.

## Important APIs/Data Structures

`struct sophgo_pin` stores a pin ID and flags. `struct sophgo_pin_mux_config` stores a resolved pin pointer and raw DT config value for each group member. `struct sophgo_cfg_ops` is the SoC behavior table for init, validation, DT post-processing, pinconf computation, pinconf writes, and mux writes. `struct sophgo_vddio_cfg_ops` provides pull, output-current, and Schmitt maps. `struct sophgo_pinctrl_data` packages pin descriptors, private pin data, operation tables, counts, and entry size. `struct sophgo_pinctrl` is runtime state.

## Control Flow

The header declares functions implemented in `pinctrl-sophgo-common.c`. Runtime flows through `sophgo_pinctrl_probe`, then DT map creation, mux setting, and pinconf setting call back into the SoC-specific ops declared in this contract. Electrical conversion helpers use VDDIO callbacks supplied by each SoC file.

## Dependencies

It depends on Linux device, mutex, spinlock, platform device, pinctrl, and internal pinctrl core declarations. It is included by both CV18xx and SG2042-style headers and common implementation files.

## Integration Points

SoC-specific files fill `struct sophgo_pinctrl_data` and pass it as OF match data. Shared ops files implement `struct sophgo_cfg_ops`. The common implementation exposes `sophgo_pinctrl_probe` for platform drivers and helper functions for shared SoC ops.

## Risks

The API assumes callbacks are present where common code calls them directly, especially `pctrl_init`, `compute_pinconf_config`, `set_pinconf_config`, and `set_pinmux_config`. Missing callbacks would crash rather than return unsupported. `pinsize` must match the concrete per-pin structure used by bsearch. Electrical callback units must match generic pinconf expectations.

## Test/Build Signals

Build signals include all included files agreeing on struct declarations and exported functions. Runtime signals include successful probe for each SoC data bundle, correct callback dispatch, valid pin lookup, and pinconf/mux operations reaching the expected SoC-specific register writers.
