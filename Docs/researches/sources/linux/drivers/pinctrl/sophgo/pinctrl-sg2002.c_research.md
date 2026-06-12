# Research: sources/linux/drivers/pinctrl/sophgo/pinctrl-sg2002.c

## Purpose

This file is the SG2002 SoC data layer for the Sophgo CV18xx pinctrl core. It defines SG2002 pin descriptors, per-pin mux/config metadata, power-domain names, voltage-dependent electrical maps, OF matching, and platform-driver registration.

## Important APIs/Data Structures

`sg2002_pindata` links SG2002 data into the common driver. It references `sg2002_pins`, `sg2002_pin_data`, `sg2002_power_domain_desc`, `sg2002_vddio_cfg_ops`, and the shared `cv1800_*` operation tables. The power-domain enum covers MIPI, USB/PLL/ETH, RTC, SD0/eMMC, and SD1. Pull callbacks return physical resistance values, while output-current and Schmitt callbacks select map arrays based on `cv1800_pin_io_type` and the domain voltage in `psmap`.

## Control Flow

The OF match `"sophgo,sg2002-pinctrl"` supplies `sg2002_pindata` to `sophgo_pinctrl_probe`. Shared CV18xx initialization maps the register resources, then common DT parsing builds pin groups. CV18xx callbacks validate mux fields and group homogeneity, and this file's VDDIO callbacks are used when pinconf code translates user-facing electrical units into register fields.

## Dependencies

The file depends on `dt-bindings/pinctrl/pinctrl-sg2002.h` and `pinctrl-cv18xx.h`. It also relies on the common Sophgo helper contract that `pindata`, `npins`, and `pinsize` describe an array of `struct cv1800_pin`.

## Integration Points

It integrates through the module platform driver and the common probe function. Device tree provides encoded mux values and `power-source`; generic pinconf clients use standard pinconf properties that the shared CV18xx code converts using SG2002 maps.

## Risks

The generated table is correctness-critical: wrong offsets, mux maximums, or IO types would program incorrect registers or reject valid states. `psmap` must contain a legal 1800/3300 value for dual-voltage pins before drive/schmitt conversion. Audio and Ethernet types have limited generic pinconf support in the shared implementation. Table sorting by pin ID is required by `sophgo_get_pin`.

## Test/Build Signals

Build signals include resolving all SG2002 binding constants and CV18xx shared symbols. Runtime tests should exercise probe, DT parsing, mux programming, both legal power-source voltages, pinconf set/get for pull and drive strength, and negative cases for unsupported electrical values.
