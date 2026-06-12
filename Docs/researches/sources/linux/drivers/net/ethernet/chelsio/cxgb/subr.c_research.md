# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb/subr.c

## Purpose

`subr.c` provides shared T1/T2 adapter support routines for the `cxgb` driver. It covers TPI register access, MI1/MDIO access, board identification, VPD and MAC address reads, link setup, external/slow interrupt dispatch, board-specific initialization, hardware module initialization, and allocation/freeing of MAC, PHY, SGE, TP, and ESPI software state.

## Important APIs/data structures

The exported hardware access APIs are `__t1_tpi_write`, `t1_tpi_write`, `__t1_tpi_read`, `t1_tpi_read`, and `t1_seeprom_read`. `t1_get_board_info` maps board IDs to the static `t1_board[]` table. `t1_link_start` and `t1_link_changed` coordinate PHY/MAC link state. `t1_interrupts_enable`, `t1_interrupts_disable`, `t1_interrupts_clear`, and `t1_slow_intr_handler` manage slow-path interrupts. `t1_init_hw_modules`, `t1_init_sw_modules`, and `t1_free_sw_modules` are the main adapter module lifecycle entry points.

`struct chelsio_vpd_t` describes the small EEPROM VPD payload read for serial and base MAC address data. The static `board_info` table binds PCI IDs to board capabilities, port count, clocks, MAC/PHY ops, MDIO ops, and product descriptions.

## Control flow

TPI access writes an address/data/control triplet, then `t1_wait_op_done` polls `A_TPI_CSR` until `F_TPIRDY` indicates completion. MDIO operations use the TPI path to program Elmer MI1 registers, either direct Clause 22 or indirect Clause 45-like access.

Software initialization records board parameters, creates SGE, ESPI, and TP state, initializes board GPIO/TPI settings, initializes MDIO, resets external PHY/MAC blocks, creates per-port PHY/MAC instances, reads each MAC address from EEPROM or MAC registers, initializes link configuration, reads PCI mode, and clears interrupts. Hardware initialization configures memory readiness if needed, initializes ESPI, resets TP, and configures SGE.

Slow interrupts read the PL cause register, mask it with `slow_intr_mask`, dispatch SGE/TP/ESPI/PCI-X/external causes, clear processed causes, and wake the threaded interrupt when process context is needed for SGE fatal work or external devices.

## Dependencies

The file includes `common.h`, `elmer0.h`, `regs.h`, `gmac.h`, `cphy.h`, `sge.h`, `tp.h`, and `espi.h`. It depends on Linux PCI config access, MMIO `readl/writel`, spinlocks, delays, netdev logging, and build-time `CONFIG_CHELSIO_T1_1G` branches for FPGA and 1G board support.

## Integration points

This is a central integration point for the T1/T2 driver. It binds board descriptors to MAC/PHY implementations, invokes SGE/TP/ESPI module APIs, feeds OS callbacks such as `t1_link_negotiated`, and exposes the PCI device table through `MODULE_DEVICE_TABLE`. External interrupt handling bridges Elmer GPIO causes to PHY and MAC ops.

## Risks

Timeouts in TPI, EEPROM, and MDIO paths can leave hardware partially configured. Many paths use board-specific GPIO and interrupt bits, so incorrect board table data can break link, reset, or interrupt routing. Slow interrupt handling deliberately disables external interrupts until the thread runs; failure to reenable elsewhere would suppress link/module events. VPD MAC address derivation increments the last byte per port and assumes the EEPROM base address is valid.

## Test/build signals

Build signals include successful compilation across normal and `CONFIG_CHELSIO_T1_1G` configurations. Runtime signals include successful PCI ID matching, clean adapter initialization and teardown, valid MAC addresses, working MDIO reads/writes, link negotiation changes reaching the MAC, interrupts enabling/clearing without storms, and no TPI/EEPROM timeout log messages during probe.
