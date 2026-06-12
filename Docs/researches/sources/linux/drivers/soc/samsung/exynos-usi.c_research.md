# Research: sources/linux/drivers/soc/samsung/exynos-usi.c

## Purpose
Configures Samsung Exynos Universal Serial Interface blocks to expose a selected protocol mode such as UART, SPI, I2C, or mixed USIv1 modes, then populates protocol child devices.

## Important APIs/Data Structures
- `enum exynos_usi_ver` distinguishes USIv1 and USIv2.
- `struct exynos_usi_variant` supplies version, SW_CONF mask, valid mode range, and clock names.
- `struct exynos_usi` stores device state, optional USI MMIO regs, clocks, mode, sysreg regmap, SW_CONF offset, and variant data.
- `exynos_usi_modes` maps DT mode indices to protocol names and register values.
- Key helpers are `exynos_usi_set_sw_conf()`, `exynos_usi_enable()`, `exynos_usi_configure()`, and `exynos_usi_unconfigure()`.

## Control Flow
Probe allocates state, gets variant data, parses DT `samsung,mode`, sysreg phandle/offset, and optional `samsung,clkreq-on`, gets clocks, maps USIv2 registers, configures the requested mode, registers a devm unconfigure action, then populates child protocol nodes. USIv1 configuration enables clocks and writes sysreg mode. USIv2 additionally clears reset and optionally forces clock request behavior; resume re-runs configuration in noirq phase.

## Dependencies
Depends on platform devices, OF/syscon phandle args, regmap, clocks, optional MMIO resources for USIv2, DT binding mode constants, and child platform population.

## Integration Points
OF compatibles: `samsung,exynos850-usi` and `samsung,exynos8895-usi`. Child UART/SPI/I2C nodes can be embedded under the USI node and are populated only after mode setup.

## Risks
Invalid `samsung,mode` values fail probe. USIv2 register access is required for reset/clock behavior; missing resource breaks probe. Resume depends on reconfiguring the mode before protocol children use the block.

## Test/Build Signals
Build with `CONFIG_EXYNOS_USI`. Runtime signals include successful protocol debug log, child device population, functional selected serial protocol, and working resume from sleep.
