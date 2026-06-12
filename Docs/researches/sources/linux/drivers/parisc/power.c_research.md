# Research: sources/linux/drivers/parisc/power.c

## Purpose
`power.c` implements the PA-RISC soft power switch driver. It enables firmware power-button handling, polls the button state, initiates an orderly shutdown after a sustained press, supports QEMU power-off, and re-enables firmware power handling on panic.

## Important APIs/Data Structures
- `kpowerswd()` is the polling kernel thread.
- `process_shutdown()` tracks press duration, prints status, updates the LCD, and signals init through `kill_cad_pid(SIGINT, 1)`.
- `pwrsw_enabled` is exposed through sysctl `kernel/soft-power`.
- `parisc_panic_block` calls `pdc_soft_power_button_panic(0)` during panic.
- `qemu_power_off()` writes the emulated power register and disables the firmware soft-power button.

## Control Flow
`init_power_sysctl()` registers the sysctl table. `power_init()` queries `pdc_soft_power_info()`, enables the firmware button with `pdc_soft_power_button(1)`, handles unavailable hardware, optionally registers a QEMU sys-off handler, starts `kpowerswd()`, and registers the panic notifier. The thread sleeps according to the enable state, reads either a real soft-power MMIO register or Gecko-style CPU diagnose register 25, resets an in-progress timer if the button is released early, and calls `process_shutdown()` while pressed. Exit stops the thread, unregisters the panic notifier, and disables the firmware button.

## Dependencies
The driver depends on PA-RISC PDC soft-power calls, GSC MMIO reads/writes, CPU diagnose register inline assembly for Gecko systems, kernel threads, sysctl, reboot/sys-off infrastructure, panic notifiers, and `lcd_print()` from the LED driver.

## Integration Points
It displays shutdown status through the chassis LCD driver, sends SIGINT to the CAD/init handler to request shutdown, and registers a system power-off handler for QEMU. The sysctl lets userspace disable polling without unloading the driver.

## Risks
The polling path assumes the button status bit semantics differ correctly between register-backed and Gecko-style machines. Some Gecko machines may not reset the diagnose flag after release, as noted in the source. `power_exit()` calls `kthread_stop(power_task)` even though `power_task` can be `NULL` when QEMU with no polling path is used. The shutdown fallback directly calls `machine_power_off()` if signaling init fails.

## Test/Build Signals
Runtime signals include boot logs identifying Gecko, register-backed, or unavailable soft-power support; `/proc/sys/kernel/soft-power`; LCD "Shutting down..." text after a sustained press; abort logs on short presses; and QEMU sys-off behavior. Hardware tests must cover both MMIO and diagnose-register button paths.
