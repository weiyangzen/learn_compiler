# Research: sources/linux/drivers/accel/ivpu/ivpu_hw_40xx_reg.h

## Purpose
Defines the 40XX/50XX-era register map used by IVPU host-IP code, covering host subsystem control, power islands, IRQs, host-interface snoop/MMU settings, CPU NoC gates, perf counters, and doorbells.

## Important APIs/Data Structures
- Host subsystem control and version registers: clock enable, reset enable, hardware/software version, and general control.
- NoC handshake and interrupt registers: `HOST_SS_NOC_*`, `TOP_NOC_*`, `HOST_SS_ICB_STATUS_*`, `ICB_CLEAR_*`, `ICB_ENABLE_*`, and `TIM_IPC_FIFO_*`.
- Power and idle controls: AON power island/isolation/trickle/status, idle generation, and 50XX power-island delay tuning registers.
- Fabric override register for 50XX: `VPU_50XX_HOST_SS_AON_FABRIC_REQ_OVERRIDE`.
- Firmware boot register: `VPU_40XX_HOST_SS_VERIFICATION_ADDRESS_LO`.
- Host interface and TBU MMU SSID validation registers.
- CPU subsystem NoC, watchdog, perf counter, IPC FIFO, and doorbell registers.

## Control Flow
This header supports register-driven flow in `ivpu_hw_ip.c`:
1. Validate NoC gating before enabling host subsystem traffic.
2. Drive power island and isolation state.
3. Program firmware entry point via verification address registers.
4. Enable/disable snoop overrides and TBU MMU SSID validation.
5. Service IPC, MMU, firewall, and watchdog interrupts.

## Dependencies
- Includes `<linux/bits.h>`.
- Consumed mainly by `ivpu_hw_ip.c` and shared low-level code paths.

## Integration Points
- Selected for `IVPU_HW_IP_40XX`, `50XX`, and, in some boot paths, reused for newer generations.
- The 50XX-specific power-delay and fabric-override registers show that this map also covers later variants beyond pure 40XX hardware.

## Risks
- The file mixes 40XX and 50XX-specific definitions, so callers must branch carefully by generation and device ID.
- Host and CPU NoC handshake bits are foundational to bring-up; wrong masks would break boot in ways that resemble hardware failure.

## Test/Build Signals
- Build signal is successful compilation of the 40XX+ hardware-control paths.
- Runtime signals are correct firmware boot, power-domain enablement, IPC traffic, and interrupt handling on Lunar Lake and newer platforms.
