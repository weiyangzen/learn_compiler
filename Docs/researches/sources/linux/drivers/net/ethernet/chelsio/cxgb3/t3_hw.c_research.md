# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb3/t3_hw.c

## Purpose

`t3_hw.c` implements Chelsio T3 hardware control outside the fast SGE datapath. It provides register helpers, MDIO/PHY operations, VPD and EEPROM access, flash/firmware handling, link state management, interrupt enable/clear/slow-path handling, SGE context programming, RSS and TP configuration, memory partitioning, protocol SRAM loading, scheduler setup, reset, and adapter preparation/initialization.

## Important APIs and data structures

- Generic register helpers: `t3_wait_op_done_val()`, `t3_write_regs()`, `t3_set_reg_field()`, and indirect/backdoor readers.
- MDIO/PHY APIs include PHY reset, advertisement, speed/duplex changes, LASI interrupt control, and PHY interrupt handling.
- Adapter discovery/configuration APIs include `t3_get_adapter_info()`, `t3_seeprom_wp()`, VPD parsing through `struct t3_vpd`, firmware version checks/loading, TP SRAM checks/loading, `t3_prep_adapter()`, `t3_replay_prep_adapter()`, and `t3_init_hw()`.
- Link APIs include `t3_link_changed()`, `t3_link_fault()`, `t3_link_start()`, and `t3_set_vlan_accel()`.
- Interrupt APIs include `t3_slow_intr_handler()`, `t3_intr_enable()`, `t3_intr_disable()`, `t3_intr_clear()`, and port-specific interrupt enable/disable helpers.
- SGE context APIs include `t3_sge_init_ecntxt()`, `t3_sge_init_flcntxt()`, `t3_sge_init_rspcntxt()`, `t3_sge_init_cqcntxt()`, `t3_sge_enable_ecntxt()`, `t3_sge_disable_fl()`, `t3_sge_disable_rspcntxt()`, `t3_sge_disable_cqcntxt()`, and `t3_sge_cqcntxt_op()`.
- `struct intr_info` provides table-driven interrupt handling metadata: mask, log message, stat index, and fatal flag.
- `struct port_type_info` maps VPD port types to PHY preparation functions.
- `struct mc7_timing_params` and MC7 helper routines support memory-controller setup.

## Control flow

Adapter preparation begins in `t3_prep_adapter()`. It detects PCI mode, records adapter info, reads revision and VPD, optionally resets the adapter, prepares SGE software defaults, prepares MC7 and TP memory parameters when memory is present, determines offload capability, prepares MC5/offload tables, performs early hardware init, initializes parity state, prepares each port PHY/MAC, derives port MAC addresses from VPD, initializes link configuration, and powers PHYs down.

Full hardware initialization is performed by `t3_init_hw()` after reset. It calibrates MAC electrical settings, partitions and initializes memory, clears SGE CQ contexts, initializes TP and ULP regions, configures PCIe/PCI-X behavior, initializes channel routing, calls `t3_sge_init()`, enables fatal parity behavior, configures GPIO interrupts, sets firmware boot information, and waits for the embedded processor to finish initialization.

Firmware and flash control flows read VPD from PCI VPD space, read/write serial flash through `sf1_read()`/`sf1_write()` and `flash_wait_op()`, validate checksums, erase the firmware sector, write image pages, and update the flash version word. Version checks compare hardware/flash versions against driver-compiled firmware and TP SRAM macros.

Link control flows call PHY operations to discover link status, gate/open MAC Rx traffic while changing state, set MAC speed/duplex/flow-control, reset XAUI paths on selected revisions, and notify OS hooks for link changes or faults.

Slow-path interrupt handling starts with `t3_slow_intr_handler()`, which reads `A_PL_INT_CAUSE0`, masks it with `adapter->slow_intr_mask`, dispatches module-specific handlers, clears processed causes, and returns whether work was found. Module handlers use `t3_handle_intr_status()` or custom logic to log warnings/alerts, increment stats, and call `t3_fatal_err()` for fatal conditions.

SGE context programming writes packed context words into `A_SG_CONTEXT_DATA*`, issues `A_SG_CONTEXT_CMD`, and waits for `F_CONTEXT_CMD_BUSY` to clear. Callers are responsible for serialization, which `sge.c` provides with `adapter->sge.reg_lock` around queue context operations.

## Dependencies

The file includes `common.h`, `regs.h`, `sge_defs.h`, and `firmware_exports.h`. It depends on Linux PCI/VPD, PCIe capability, delay, Ethernet address, and kernel logging facilities through included common headers. It calls many local module helpers by name, including PHY prep functions, MAC helpers, MC5/MC7 helpers, OS notification hooks, and SGE initialization from `sge.c`.

## Integration points

- `sge.c` relies on this file for SGE hardware context lifecycle and global SGE register initialization.
- The top-level adapter bring-up path uses `t3_prep_adapter()` before runtime configuration and `t3_init_hw()` after reset.
- Firmware-management paths use `t3_get_fw_version()`, `t3_check_fw_version()`, `t3_load_fw()`, `t3_get_tp_version()`, `t3_check_tpsram_version()`, `t3_check_tpsram()`, and `t3_set_proto_sram()`.
- Link and PHY integration is exposed through `t3_link_start()`, `t3_link_changed()`, `t3_link_fault()`, `t3_phy_intr_handler()`, and OS callbacks.
- Interrupt integration supplies slow interrupt setup/teardown and fatal/error handling used by the fast interrupt handlers selected in `sge.c`.
- RSS, VLAN, MTU, congestion control, trace filter, and scheduler functions expose hardware tuning points to higher driver layers.

## Risks

- Hardware register sequences are order-sensitive and revision-sensitive. Missing flush reads, wrong masks, or reordered writes can break reset, context setup, interrupt masking, or embedded processor boot.
- Flash update code can corrupt firmware if size, checksum, sector erase, page programming, or verification logic is changed incorrectly.
- VPD parsing assumes specific field lengths and encoding. Bad parsing can misconfigure clocks, memory timings, port types, MAC addresses, and MDIO speed.
- SGE context functions require 4 KiB-aligned rings and serialized context commands. Violating either can return errors or program invalid DMA contexts.
- Slow interrupt handling treats many conditions as fatal. Mask changes can either hide serious errors or trigger unnecessary adapter shutdowns.
- Link handling gates Rx traffic and manipulates MAC/PHY/XAUI state; races with traffic or interrupts can cause dropped packets or stale link state notifications.

## Test and build signals

- Build signals include successful compilation against all register macros, SGE bitfield macros, PHY prep functions, firmware version macros, and adapter/common structures.
- Bring-up signals include valid VPD reads, successful reset, no parity-init failures, successful hardware initialization, firmware/uP initialization completion, and successful SGE context creation by `sge.c`.
- Runtime signals include clean interrupt enable/disable/clear behavior, no unexpected fatal interrupt alerts, stable link up/down notifications, correct VLAN acceleration toggling, successful RSS table programming, and correct firmware/TP SRAM version checks.
- Hardware coverage should include PCIe and PCI-X variants, T3 revisions A/B/C paths, one- and two-port channel maps, offload-present and NIC-only configurations, and PHYs with and without interrupts.
