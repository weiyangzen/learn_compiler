# Research: sources/linux/drivers/accel/ivpu/ivpu_hw_ip.h

## Purpose
Declares the host-IP register control layer for IVPU: subsystem configuration, power-domain enable, MMU/TBU enablement, firmware CPU boot, IRQ handling, doorbells, and IPC FIFO access.

## Important APIs/Data Structures
- Bring-up and power APIs: `ivpu_hw_ip_host_ss_configure`, `ivpu_hw_ip_idle_gen_enable/disable`, `ivpu_hw_ip_pwr_domain_enable`, `ivpu_hw_ip_host_ss_axi_enable`, `ivpu_hw_ip_top_noc_enable`.
- Firmware boot helpers: `ivpu_hw_ip_snoop_disable`, `ivpu_hw_ip_tbu_mmu_enable`, `ivpu_hw_ip_soc_cpu_boot`, `ivpu_hw_ip_wdt_disable`.
- Diagnostics and IRQ APIs: `ivpu_hw_ip_diagnose_failure`, `ivpu_hw_ip_irq_clear`, `ivpu_hw_ip_irq_handler_37xx`, `ivpu_hw_ip_irq_handler_40xx`, `ivpu_hw_ip_irq_enable`, `ivpu_hw_ip_irq_disable`.
- Runtime-access helpers: `ivpu_hw_ip_read_perf_timer_counter`, `ivpu_hw_ip_ipc_rx_count_get`, `ivpu_hw_ip_ipc_rx_addr_get`, `ivpu_hw_ip_ipc_tx_set`, `ivpu_hw_ip_db_set`.
- 50XX-specific hooks: `ivpu_hw_ip_fabric_req_override_enable_50xx` and `_disable_50xx`.

## Control Flow
The declared interface maps directly onto the host-side hardware sequence:
1. Validate host subsystem state.
2. Enable clocks, resets, AXI, and NoC paths.
3. Program TBU/MMU and snoop overrides.
4. Boot the firmware CPU.
5. Service host-IP IRQs and communicate through doorbells and IPC FIFOs.

## Dependencies
- Includes `ivpu_drv.h`.
- Implemented by `ivpu_hw_ip.c`.

## Integration Points
- `ivpu_hw.c`, `ivpu_ipc.c`, and firmware boot code rely on this layer.
- Host-IP IRQ handlers invoke MMU, IPC, and PM recovery subsystems.

## Risks
- This is the most revision-sensitive interface in the driver; wrong generation routing means wrong registers and broken bring-up.
- IRQ handling and boot control sit on the same path, so regressions here tend to be catastrophic.

## Test/Build Signals
- Build signal is strong because many call sites depend on these prototypes.
- Runtime signals are successful power-domain bring-up, firmware boot, IPC traffic, doorbell signaling, and interrupt delivery.
