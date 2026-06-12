# Research: sources/linux/drivers/phy/allwinner/phy-sun9i-usb.c

## Purpose

This file implements the Allwinner sun9i/A80 USB PHY driver for individual USB2 host PHYs, including optional HSIC mode setup. It provides a simple generic PHY provider with init/exit sequencing for clocks, reset, and PMU passby bits.

## Important APIs/Data Structures

- `struct sun9i_usb_phy` stores the generic PHY, PMU MMIO base, reset, primary clock, optional HSIC clock, and USB PHY interface type.
- `sun9i_usb_phy_passby()` toggles AHB burst/alignment/ULPI bypass bits and HSIC-specific bits when needed.
- `sun9i_usb_phy_ops` exposes `.init` and `.exit`.

## Control Flow

- `sun9i_usb_phy_probe()` detects PHY interface mode from device tree, obtains HSIC-specific resources or normal PHY resources, maps PMU MMIO, creates the PHY, attaches driver data, and registers `of_phy_simple_xlate`.
- `sun9i_usb_phy_init()` enables the main clock, optional HSIC clock, deasserts reset, and enables passby mode.
- `sun9i_usb_phy_exit()` disables passby mode, asserts reset, and disables clocks.

## Dependencies

- Generic PHY framework, clock framework, reset controller, platform MMIO resources, USB OF helper, and OF matching.
- Device tree compatible `allwinner,sun9i-a80-usb-phy`.
- Resource names differ by mode: HSIC uses `hsic_480M`, `hsic_12M`, and `hsic`; non-HSIC uses `phy`.

## Integration Points

- USB host controllers consume this PHY through the generic PHY provider.
- Device tree `phy_type`/USB PHY mode determines whether HSIC-specific resources and register bits are used.
- The Allwinner PHY Makefile builds this object through `CONFIG_PHY_SUN9I_USB`.

## Risks

- HSIC and normal PHY modes require different clocks and reset names; incorrect bindings cause probe failure.
- Passby bits are written directly to the PMU resource, so register layout must match the sun9i hardware block.
- Init failure unwind must disable any clock enabled before a later step fails.

## Test/Build Signals

- Build signal is successful compilation with `PHY_SUN9I_USB`.
- Runtime signal is PHY provider registration for the A80 compatible.
- Functional tests should cover both HSIC and standard USB host configurations where hardware is available.
- Repeated bind/unbind or module load/unload should confirm clock/reset cleanup.
