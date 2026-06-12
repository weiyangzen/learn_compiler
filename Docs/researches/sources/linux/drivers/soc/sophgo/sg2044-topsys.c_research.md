# Research: sources/linux/drivers/soc/sophgo/sg2044-topsys.c

## Purpose
This file implements the Sophgo SG2044 TOP system controller as an MFD parent. Its immediate role is to instantiate a PLL clock child device from the top syscon node.

## Important APIs/data structures
`sg2044_topsys_subdev` contains one MFD cell named `sg2044-pll`. `sg2044_topsys_probe()` calls `devm_mfd_add_devices()`. `sg2044_topsys_of_match` binds the driver to `sophgo,sg2044-top-syscon`.

## Control flow
On probe, the platform driver allocates no private state and simply registers the child MFD cells under the parent device with automatic platform IDs. Module setup is handled by `module_platform_driver()`.

## Dependencies
The driver depends on the Linux MFD core, platform driver infrastructure, OF matching, and a compatible devicetree node for the SG2044 top syscon block.

## Integration points
The generated `sg2044-pll` child is the integration point for the PLL clock driver. Kconfig selects `MFD_CORE`, and the Makefile builds this object when `CONFIG_SOPHGO_SG2044_TOPSYS` is enabled.

## Risks
Because the parent passes no register resources or regmap explicitly, child drivers must rely on the platform/MFD binding conventions available for this syscon. Probe currently cannot validate that the expected PLL child driver is available.

## Test/build signals
Build with `CONFIG_SOPHGO_SG2044_TOPSYS=y/m`. Runtime signals are successful binding to `sophgo,sg2044-top-syscon`, child platform device creation, and subsequent `sg2044-pll` probe.
