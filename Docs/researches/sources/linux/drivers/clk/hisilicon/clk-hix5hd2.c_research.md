# Research: sources/linux/drivers/clk/hisilicon/clk-hix5hd2.c

## Purpose
Defines the Hix5hd2 clock tree, including fixed roots, muxes, simple gates/resets, and a small set of complex clocks that need coordinated control of controller and PHY registers.

## Important APIs/Data Structures
Uses standard HiSilicon descriptor arrays plus the local `struct hix5hd2_complex_clock` description and runtime `struct hix5hd2_clk_complex`. Two custom op tables exist: `clk_ether_ops` for Ethernet bring-up sequencing and `clk_complex_ops` for generic multi-register enable/disable handling.

## Control Flow
`hix5hd2_clk_init()` allocates clock data, registers fixed-rate, mux, and gate tables, then calls `hix5hd2_clk_register_complex()` for SATA, USB, and MAC clocks. Ethernet prepare/unprepare toggles controller reset and PHY control bits with mandated delays; generic complex clocks just assert/deassert clock and reset masks.

## Dependencies
Depends on shared HiSilicon clock helpers, DT binding IDs from `hix5hd2-clock.h`, and direct MMIO sequencing with `mdelay()` for PHY stabilization.

## Integration Points
Exposes a DT onecell provider under `hisilicon,hix5hd2-clock`. Peripheral drivers for flash, MMC, Ethernet, SATA, USB, and watchdog consume the registered clock names and IDs.

## Risks
The complex-clock sequences are hardware-specific and timing-sensitive; changing masks or delays can break PHY bring-up in non-obvious ways. The custom complex registration function has no unwind path for partial failure and uses raw `clk_register()` allocations, so probe-time errors can leak individual registrations.

## Test/Build Signals
Early OF registration via `CLK_OF_DECLARE` is the build/runtime entry point. Practical signals include successful MAC/SATA/USB initialization and no `failed to register clock` errors from the complex registration loop.
