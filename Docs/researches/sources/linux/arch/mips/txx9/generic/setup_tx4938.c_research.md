# Research: sources/linux/arch/mips/txx9/generic/setup_tx4938.c

## Purpose
Handles platform setup for `sources/linux/arch/mips/txx9/generic/setup_tx4938.c`, including machine identification, memory or device registration, and wiring generic MIPS hooks into board-specific behavior.

## Important APIs/Data Structures
- function `tx4938_wdr_init()` calling `____raw_readq, pr_warn, read_c0_errorepc`
- function `tx4938_wdt_init()` calling `txx9_wdt_init, TX4938_TMR_REG`
- function `tx4938_machine_restart()` calling `local_irq_disable, pr_emerg, Rebooting`
- function `tx4938_be_handler()` calling `console_verbose, pr_err, ____raw_readq`
- function `tx4938_be_init()` calling `mips_set_be_handler`
- function `tx4938_setup()` calling `txx9_reg_res_init, TX4938_REV_PCODE, set_c0_config`
- function `tx4938_time_init()` calling `____raw_readq, txx9_clockevent_init, TX4938_TMR_REG`
- function `tx4938_sio_init()` calling `__raw_readq, txx9_sio_init, TX4938_SIO_REG`
- macro `TX4938_SRAM_SIZE`

## Control Flow
- Top-level execution visible in this file follows the function order: `tx4938_wdr_init()` -> `____raw_readq, pr_warn, read_c0_errorepc, WatchDogReset`; `tx4938_wdt_init()` -> `txx9_wdt_init, TX4938_TMR_REG`; `tx4938_machine_restart()` -> `local_irq_disable, pr_emerg, Rebooting, ____raw_readq`; `tx4938_be_handler()` -> `console_verbose, pr_err, ____raw_readq, tx4927_report_pcic_status`; `tx4938_be_init()` -> `mips_set_be_handler`; `tx4938_setup()` -> `txx9_reg_res_init, TX4938_REV_PCODE, set_c0_config, TX4938_EBUSC_CR`; `tx4938_time_init()` -> `____raw_readq, txx9_clockevent_init, TX4938_TMR_REG, TX4938_IR_TMR`.
- Registration hooks connect the file into boot/runtime via `late_initcall(tx4938_late_init)`.

## Dependencies
- Included headers: `linux/init.h`, `linux/ioport.h`, `linux/delay.h`, `linux/param.h`, `linux/ptrace.h`, `linux/mtd/physmap.h`, `linux/platform_device.h`, `linux/platform_data/txx9/ndfmc.h`, `asm/reboot.h`, `asm/traps.h`.
- Subsystem dependencies are visible through calls such as `panic`, `__raw_readq`, `platform_device_alloc`.

## Integration Points
- Kernel hook: `late_initcall(tx4938_late_init)`.

## Risks
- The code is tightly coupled to fixed hardware register layouts or address maps, so silent platform drift can break it without type-system protection.
- Failure handling is coarse-grained in places, often escalating directly to restart, panic, or permanent halt rather than staged recovery.
- Behavior is configuration-dependent, so uncommon ABI or SoC combinations can diverge from the best-tested path.

## Test/Build Signals
- The file participates in boot-time execution through initcall hooks, so successful early boot on the target platform is a key integration signal.
