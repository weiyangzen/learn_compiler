# Research: sources/linux/drivers/mfd/db8500-prcmu.c

## Purpose
This file implements the ST-Ericsson DB8500 PRCMU interface driver. It controls SoC power states, OPPs, clocks, PLLs, ePOD power domains, auto power management, watchdogs, temperature monitoring, ABB I2C mailbox access, reset handling, PRCMU interrupt demultiplexing, firmware version discovery, regulators, and MFD child registration.

## Important APIs/Data Structures
- Exported/visible APIs include `db8500_prcmu_read()`, `db8500_prcmu_write()`, `db8500_prcmu_set_power_state()`, `db8500_prcmu_set_arm_opp()`, `db8500_prcmu_request_clock()`, `prcmu_set_clock_rate()`, watchdog helpers, hotmon helpers, ABB read/write helpers, and reset helpers.
- Mailbox state is represented by per-mailbox lock/completion/status structures and request/ack offsets.
- `clk_mgt`, `dsiclk`, and `dsiescclk` tables describe PRCMU-managed clocks.
- `common_prcmu_devs` and `db8500_prcmu_devs` register watchdog, cpuidle, regulator, and thermal children.
- `db8500_irq_domain` maps PRCMU wakeup bits to Linux IRQs.

## Control Flow
Early initialization maps PRCMU firmware data and registers through `db8500_prcmu_early_init()`. The platform probe maps PRCMU and TCDM memory, initializes PRCM registers, clears pending mailbox interrupts, requests the PRCMU IRQ, creates the IRQ domain, configures ESRAM sleep, and registers MFD children plus AB8500/AB8505 child devices discovered in the device tree. Runtime APIs serialize mailbox commands, write request payloads, trigger firmware mailboxes, wait for acknowledgements, and decode status registers.

## Dependencies
- DB8500 PRCMU register macros from `db8500-prcmu-regs.h`.
- Kernel IRQ domains, threaded IRQs, completions, spinlocks, mutexes, I/O accessors, platform resources, OF helpers, MFD core, and regulator data structures.
- Public DBX500 PRCMU and AB8500 headers.

## Integration Points
- Platform driver compatible `stericsson,db8500-prcmu`.
- Child devices use the PRCMU IRQ domain and regulator init data.
- Other DB8500 platform code calls the exported PRCMU clock, power, watchdog, hotmon, and ABB helpers.
- AB8500/AB8505 registration is derived from child nodes under the PRCMU DT node.

## Risks
- Mailbox protocols are timing- and firmware-dependent; missing completions or wrong headers can hang or misconfigure power state.
- Many APIs manipulate shared SoC-wide clocks and power domains, so local changes can affect unrelated devices.
- IRQ bit mappings are manually translated because firmware wakeup bits are sparse and unstable.
- Some failure paths after IRQ request do not undo all prior global setup, making probe error handling delicate.

## Test/Build Signals
- Build signal is successful `core_initcall(db8500_prcmu_init)` registration and resolution of exported PRCMU APIs.
- Runtime should print `DB8500 PRCMU initialized` after MFD child registration.
- Validation should cover mailbox acknowledgements, clock rate changes, wakeup IRQ delivery, regulator registration, watchdog commands, ABB access, and reset-code readback.
