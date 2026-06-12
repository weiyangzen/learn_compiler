# Research: sources/linux/include/linux/pinctrl/pinmux.h

## Purpose
Defines the pinmux provider operation table for controllers that can assign pins or groups to hardware functions and optionally handle GPIO muxing.

## Important APIs/Data Structures
`struct pinmux_ops` includes callbacks for pin request/free, function count/name/group enumeration, GPIO-function detection, mux selection, GPIO request/disable, GPIO direction setup, and a `strict` ownership policy flag.

## Control Flow
The core first requests pins, enumerates functions and groups, then calls `set_mux()` for selected function/group pairs. GPIO users may flow through `gpio_request_enable()`, `gpio_disable_free()`, and `gpio_set_direction()` when the controller supports per-pin GPIO muxing.

## Dependencies
Includes `linux/types.h`; forward-declares `pinctrl_dev` and `pinctrl_gpio_range`.

## Integration Points
Referenced by `struct pinctrl_desc` as `pmxops` and coordinated with `pinctrl_ops` group definitions and GPIO ranges from `pinctrl.h`.

## Risks
`strict` changes ownership behavior and can expose bugs where a board expects concurrent GPIO and mux use. `function_is_gpio()` is only suitable for controllers with a clear GPIO function selector model.

## Test/Build Signals
Build pinmux-capable drivers and exercise function enumeration, mux selection, GPIO request/free, and direction changes. Conflict tests should cover strict and non-strict ownership.
