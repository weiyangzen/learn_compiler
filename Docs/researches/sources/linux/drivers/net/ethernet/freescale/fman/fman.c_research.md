# Research: sources/linux/drivers/net/ethernet/freescale/fman/fman.c

## Purpose
This file implements the Freescale/NXP DPAA Frame Manager core platform driver. It discovers an FMan instance from device tree, maps the hardware blocks, initializes shared FMan resources, manages global interrupts, and exports services used by FMan ports and MAC drivers.

## Important APIs/Data Structures
Important exported APIs include `fman_bind()`, `fman_register_intr()`, `fman_unregister_intr()`, `fman_set_port_params()`, `fman_reset_mac()`, `fman_set_mac_max_frame()`, `fman_get_revision()`, `fman_get_qman_channel_id()`, `fman_get_bmi_max_fifo_size()`, `fman_get_mem_region()`, `fman_get_max_frm()`, and `fman_get_rx_extra_headroom()`. Internal register maps include `struct fman_fpm_regs`, `struct fman_bmi_regs`, `struct fman_qmi_regs`, `struct fman_dma_regs`, `struct fman_iram_regs`, and `struct fman_hwp_regs`. Runtime state is split between `struct fman_state_struct`, temporary `struct fman_cfg`, and the public `struct fman` from `fman.h`.

## Control Flow
Module load registers a platform driver matching `fsl,fman`. Probe calls `read_dts_node()` to read `cell-index`, IRQs, clock rate, QMan channel range, MURAM resource, MMIO resource, and child devices. `fman_config()` allocates state/config objects, initializes MURAM, records register base offsets, sets defaults, reads the FMan revision, and applies SoC-specific limits. `fman_init()` saves LIODN state, resets the hardware, clears IRAM, initializes DMA/FPM/BMI/QMI/parser blocks, allocates MURAM FIFO space, initializes KeyGen, enables the FMan, enables timestamping, and releases the temporary config.

## Dependencies
The file depends on Linux platform and OF infrastructure, clocks, interrupt registration, big-endian MMIO helpers, delay/polling helpers, module parameters, and Freescale GUTS registers for selected PowerPC reset errata. It directly uses `fman_muram_init()`/`fman_muram_alloc()` and `keygen_init()` from sibling files.

## Integration Points
MAC drivers register normal and error callbacks through `fman_register_intr()`, and FMan IRQ handlers dispatch pending MAC bits through the `intr_mng` table. Port drivers pass resource requirements through `fman_set_port_params()`, which updates task, DMA, FIFO, LIODN, QMI threshold, and maximum-frame state. Device tree children are populated during core probe, and consumers later obtain the FMan handle with `fman_bind()`.

## Risks
Hardware programming relies on exact revision-dependent constants, reset timing, and big-endian register layout. Several error paths manually free partially initialized resources, and `fman_config()` can free the `fman` object it was passed. Interrupt dispatch assumes registered callbacks are valid for the pending MAC events. Global module parameters for max frame size and RX headroom are lazily validated, so callers observe corrected values only after first use.

## Test/Build Signals
Build coverage should validate exported symbols, device-tree matching, and availability of CONFIG-dependent code such as `CONFIG_PPC`, `CONFIG_FSL_PAMU`, and `CONFIG_DPAA_ERRATUM_A050385`. Runtime signals include successful `FMan%d probed` logging, child device population, nonzero clock/QMan data, successful MURAM FIFO allocation, working MAC IRQ callbacks, and warning/error logs for invalid boot parameters, reset timeouts, QMI halt, or hardware ECC events.
