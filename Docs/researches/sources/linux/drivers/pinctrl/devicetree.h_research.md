# Research: sources/linux/drivers/pinctrl/devicetree.h

## Purpose

This header declares the pinctrl subsystem's device-tree integration functions and supplies no-op or error-returning stubs when OF support is disabled.

## Important APIs/Data Structures

The main APIs are `pinctrl_dt_to_map()`, `pinctrl_dt_free_maps()`, `pinctrl_count_index_with_args()`, and `pinctrl_parse_index_with_args()`. It forward-declares `device_node`, `of_phandle_args`, `pinctrl`, and `pinctrl_dev`.

## Control Flow

With `CONFIG_OF`, callers use the real functions from `devicetree.c`. Without OF, `pinctrl_dt_to_map()` returns 0, `pinctrl_dt_free_maps()` is empty, and indexed argument helpers return `-ENOTSUPP`.

## Dependencies

The header depends on kernel errno definitions through includers and on `CONFIG_OF` to select real declarations versus static inline stubs.

## Integration Points

`core.c` calls `pinctrl_dt_to_map()` while creating per-device pinctrl handles and calls `pinctrl_dt_free_maps()` during teardown. Pin controller drivers or binding helpers can use the indexed argument utilities to parse controller-specific pinctrl arrays.

## Risks

Callers must tolerate no-op behavior when OF is disabled. The stubs make DT parsing disappear cleanly, but code that requires parsed indexed arguments must handle `-ENOTSUPP`. Header consumers must include enough OF type definitions before dereferencing forwarded types.

## Test/Build Signals

Build signals are successful compilation with both `CONFIG_OF=y` and `CONFIG_OF=n`. Runtime signals are indirect: OF systems should create maps from DT, while non-OF builds should still allow static mapping registration.
