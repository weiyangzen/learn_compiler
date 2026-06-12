# Research: sources/linux/arch/powerpc/platforms/83xx/usb_831x.c

## Purpose
This file configures the SoC-level USB clocks, pinmux, and PHY mode for 831x/8308/8315-class 83xx systems.

## Important APIs/Data Structures
The only exported API is `mpc831x_usb_cfg()`. It uses the register masks and offsets declared in `mpc83xx.h` and consumes DT properties such as `phy_type` and `dr_mode`.

## Control Flow
The helper finds the `fsl-usb2-dr` node, maps a small IMMR window, chooses the SCCR USB clock ratio based on the parent IMMR compatible, and if needed configures ULPI pinmux in SICRL/SICRH. It then maps the USB controller registers and, depending on `phy_type`, programs internal UTMI reference selection or external ULPI clock/OTG mode bits.

## Dependencies
Depends on OF lookup, IMMR/USB resource mapping, SoC frequency/pinmux register definitions, and big-endian MMIO helpers.

## Integration Points
Called by board files such as `mpc830x_rdb.c` and `mpc831x_rdb.c`.

## Risks
The code reads `immr_node` after calling `of_node_put(immr_node)`, so the lifetime assumptions are subtle and easy to get wrong. Behavior is tightly coupled to DT `phy_type` strings and IMMR compatible names.

## Test/Build Signals
Build signals are successful export and linkage into 831x-family board files. Runtime indicators include warnings for unsupported PHY types and correct USB bring-up on matching hardware.
