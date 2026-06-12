# Research: sources/linux/drivers/accel/ivpu/ivpu_hw_ip.c

## Purpose
Implements host-side IVPU register control across hardware generations: host subsystem validation, power-domain and NoC enablement, snoop and TBU MMU programming, firmware CPU boot, watchdog disable, IPC FIFO access, doorbells, IRQ dispatch, and failure diagnosis.

## Important APIs/Data Structures
- Host subsystem setup: `ivpu_hw_ip_host_ss_configure` and a large family of generation-specific NoC/clock/reset helpers.
- Power-domain sequence: `ivpu_hw_ip_pwr_domain_enable`, power-island delay programming, isolation control, and top-NoC enable paths.
- Firmware boot path: `ivpu_hw_ip_snoop_disable`, `ivpu_hw_ip_tbu_mmu_enable`, `ivpu_hw_ip_soc_cpu_boot`, `get_entry_point_addr`, and watchdog disable helpers.
- Runtime-access helpers: `ivpu_hw_ip_read_perf_timer_counter`, IPC RX count/address getters, IPC TX setter, and doorbell setters.
- IRQ control/handling: `ivpu_hw_ip_irq_enable`, `ivpu_hw_ip_irq_disable`, `ivpu_hw_ip_irq_clear`, `ivpu_hw_ip_irq_handler_37xx`, `ivpu_hw_ip_irq_handler_40xx`, and failure diagnosis.

## Control Flow
Key hardware flow is:
1. Validate host-subsystem NoC handshake state and, on 37XX, clear reset/barrier state.
2. Enable power islands, clocks, reset release, AXI, and top NoC in a generation-specific order.
3. Program TBU MMU SSID validation and snoop behavior according to platform and force-snoop settings.
4. Boot firmware by programming the entry point and enabling CPU-side access to top MMIO.
5. Enable host-IP interrupts, then route interrupt causes to MMU, IPC, watchdog-recovery, or firewall accounting handlers.
6. Expose doorbell and IPC FIFO primitives used by higher-level IPC/job code.

## Dependencies
- Includes IVPU driver/firmware/GEM/hardware/MMU/PM headers plus both 37XX and 40XX register maps and the shared register IO layer.

## Integration Points
- `ivpu_hw.c` uses this file for host/IP bring-up and firmware boot.
- `ivpu_ipc.c` depends on the FIFO count/address and TX-doorbell helpers.
- MMU and PM recovery code are invoked directly from IRQ handlers here.

## Risks
- This file encodes the most detailed hardware sequencing in the driver; small mistakes in register ordering or generation branching can prevent boot entirely.
- There appear to be suspicious cross-generation references in the power-island helpers where 37XX/40XX register names are swapped, which is worth manual validation against hardware docs.
- IRQ handlers must clear sources before dispatching follow-on work, so race and ordering bugs are high impact.

## Test/Build Signals
- Build signal is strong because low-level bring-up and IPC rely on these symbols.
- Runtime signals include successful power-domain enablement, firmware CPU boot, IPC traffic, MMU interrupt handling, watchdog recovery triggering, and firewall IRQ accounting.
