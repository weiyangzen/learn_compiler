# Research: sources/linux/drivers/pinctrl/cix/pinctrl-sky1.h

## Purpose

This header defines the shared Sky1 pinctrl data model used by the Cix Sky1 table file and its base implementation. It is the contract between SoC-specific pad tables and the common Sky1 probe logic.

## Important APIs/Data Structures

`struct sky1_pinctrl_group` describes a single group with name, config value, and pin number. `struct sky1_pin_desc` wraps a generic `pinctrl_pin_desc` plus a list of function group names and a count. `struct sky1_pinctrl_soc_info` is the SoC-level table pointer and pin count. `struct sky1_pinctrl` is the runtime controller state with device pointer, registered pinctrl device, MMIO base, SoC info, generated groups, and group-name storage.

`SKY_PINFUNCTION(_pin, _func)` is the table-construction macro used by `pinctrl-sky1.c`. The exported local entry point is `sky1_base_pinctrl_probe()`.

## Control Flow

This header does not execute code. Its structures guide probe-time behavior: a platform-specific file selects a `sky1_pinctrl_soc_info`, then the base probe allocates/populates `struct sky1_pinctrl` and registers with the pinctrl framework.

## Dependencies

The declarations rely on kernel pinctrl descriptors, platform devices, MMIO pointers, and `ARRAY_SIZE`. The header assumes including C files provide the relevant kernel headers before use.

## Integration Points

The main integration point is the base-probe interface. SoC table files feed `sky1_pin_desc` arrays into it, while the base implementation is expected to expose pinctrl/pinmux behavior using the common Linux pinctrl APIs.

## Risks

Because function groups are represented as raw string arrays, table names must match generated or parsed group names exactly. The header does not encode ownership or lifetime rules for `groups` and `grp_names`; callers must follow the base driver's allocation model. Any mismatch between `nfunc` and the array contents is hidden behind the macro and depends on correct use.

## Test/Build Signals

A useful build signal is successful compilation of both the Sky1 SoC table and base implementation with this header. Runtime validation should confirm all table pins appear under pinctrl debugfs and that each advertised function resolves to an expected group.
