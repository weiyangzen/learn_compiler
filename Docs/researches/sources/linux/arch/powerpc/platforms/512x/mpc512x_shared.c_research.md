# Research: sources/linux/arch/powerpc/platforms/512x/mpc512x_shared.c

## Purpose
This file contains the shared MPC512x platform implementation: restart handling, DIU framebuffer preservation, IPIC setup, platform-device population, PSC FIFO sizing, early clock/bootstrap init, and LocalPlus Bus chip-select reconfiguration.

## Important APIs/Data Structures
`reset_module_base` drives software reset. `struct fsl_diu_shared_fb` caches DIU descriptor/gamma/framebuffer metadata across boot. Public APIs include `mpc512x_restart()`, `mpc512x_init_IRQ()`, `mpc512x_init_early()`, `mpc512x_init()`, `mpc512x_setup_arch()`, `mpc512x_select_psc_compat()`, and exported `mpc512x_cs_config()`.

## Control Flow
`mpc512x_init_early()` maps reset hardware and optionally snapshots a preinitialized DIU. `mpc512x_init()` initializes clocks, populates OF platform devices, and allocates PSC FIFO slices by scanning PSC nodes and programming FIFO control registers. `mpc512x_setup_arch()` reserves any inherited DIU framebuffer and installs DIU callbacks. `mpc512x_init_IRQ()` finds and initializes the IPIC. `mpc512x_cs_config()` lazily maps the LPC block and rewrites chip-select configuration registers.

## Dependencies
Depends on OF platform population, memblock, framebuffer DIU support, IPIC, common clock init from `clock-commonclk.c`, and MPC512x register definitions from arch headers.

## Integration Points
Board files call these entry points directly. The DIU path integrates with `diu_ops`, clock setup calls `mpc5121_clk_init()`, and LocalBus clients can call the exported chip-select API.

## Risks
Several behaviors trust firmware state, especially DIU preservation and FIFO sizing properties. PSC FIFO allocation is first-fit and can run out of the fixed 4 KiB pool. `mpc512x_restart()` spins forever if reset registers were not mapped.

## Test/Build Signals
Build signals are the exported symbols and optional `CONFIG_FB_FSL_DIU` branches. Runtime signals include DIU warnings, FIFO-size/property diagnostics, IPIC initialization, and restart errors when reset mapping is absent.
