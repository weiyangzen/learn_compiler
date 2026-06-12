# Research: sources/linux/drivers/gpu/drm/bridge/samsung-dsim.c

## Purpose
Implements a reusable Samsung DSIM MIPI DSI host and DRM bridge driver for Exynos-family and i.MX8M-compatible DSIM controllers. It configures controller registers, PLL and D-PHY timing, packet transfer, interrupts, runtime power, downstream panel/bridge attachment, and platform-specific host hooks.

## Important APIs/data structures
The driver relies on `struct samsung_dsim` and related platform definitions from `<drm/bridge/samsung-dsim.h>`. Local register indexing uses `enum reg_idx`, per-SoC constants use `enum reg_value_idx`, register-offset arrays, clock-bulk arrays, and `struct samsung_dsim_driver_data` instances for Exynos3/4/5/5422/5433/7870 and i.MX8M variants. Important callbacks include `samsung_dsim_probe()`, `samsung_dsim_remove()`, `samsung_dsim_host_attach()`, `samsung_dsim_host_transfer()`, bridge atomic callbacks, `samsung_dsim_irq()`, and runtime PM operations exported as `samsung_dsim_pm_ops`.

## Control flow
Probe allocates bridge state, initializes transfer queues/completions, obtains platform data from OF match, gets regulators, clocks, MMIO, optional PHY, IRQ, and DT timing properties, then enables runtime PM and registers the MIPI DSI host through platform host ops. A DSI peripheral attach discovers a child or graph-connected panel/bridge, creates a panel bridge when needed, registers the DRM bridge, optionally registers a TE IRQ for command-mode panels, and stores lanes/format/mode flags. Atomic pre-enable resumes power and initializes hardware immediately on non-Exynos platforms; DSI transfers on Exynos also call `samsung_dsim_init()` lazily. Initialization resets the block, enables IRQs, programs PLL/escape clocks, sets PHY timings, enables lanes, and verifies lane stop state. Packet transfer builds a MIPI DSI packet, queues it, writes payload/header FIFO, waits for IRQ-driven completion, and drains RX FIFO for read responses.

## Dependencies
Depends on Linux clocks, regulators, PHY framework, platform device resources, IRQs, OF graph parsing, MIPI DSI packet helpers, media bus formats, and DRM bridge/panel infrastructure. Platform-specific behavior depends on `<drm/bridge/samsung-dsim.h>` data structures and optional `samsung_dsim_host_ops`. D-PHY timing calculation uses `phy_mipi_dphy_get_default_config_for_hsclk()`.

## Integration points
The file is both a platform driver for `fsl,imx8mm-mipi-dsim` and `fsl,imx8mp-mipi-dsim` and an exported helper implementation for other DSIM platform glue through `samsung_dsim_probe()`, `samsung_dsim_remove()`, and `samsung_dsim_pm_ops`. It registers as a MIPI DSI host, then appears in the DRM encoder chain as a bridge to the attached panel or downstream bridge. Atomic bus-format negotiation returns one input format, and `atomic_check()` adjusts sync polarities for i.MX8M glue and rounds horizontal front porch timing for multi-lane video sync.

## Risks
This file is highly SoC-variant sensitive: register offsets, bit positions, PLL limits, clock names, and timing constants differ by `driver_data`. Transfer completion depends on IRQ masks and FIFO status bits, so lost interrupts or a bad `has_broken_fifoctrl_emptyhdr` flag can stall packet IO. Runtime PM state bits gate host transfers and display enable, making ordering between panel callbacks and DSIM initialization important. DT parsing assumes an endpoint from graph port 1 before reading `data-lanes`; a missing endpoint can risk null dereference. The checked-in source also shows duplicated lines and an extra brace in the reset/DT-read area, which are build-risk signals independent of runtime behavior.

## Test/build signals
Build signals include successful compilation against the public Samsung DSIM bridge header, exported symbols, and the platform driver OF table. Runtime confidence comes from host registration, panel attach/detach, runtime resume/suspend, PLL lock, lane stop-state detection, successful DCS/generic command transfers, IRQ-driven RX/TX completion, TE IRQ operation for command mode, and stable video output across i.MX8MM and i.MX8MP polarity requirements.
