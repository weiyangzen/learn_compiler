# Research: sources/linux/arch/mips/lantiq/falcon/reset.c

## Purpose
- Registers Falcon machine restart, halt, and power-off callbacks and implements restart by programming Falcon boot and watchdog registers directly.

## Important APIs/Data Structures
- `ltq_boot_select()` is a dummy exported helper that reports `BS_SPI` as the boot source.
- `machine_restart()`, `machine_halt()`, and `machine_power_off()` back `_machine_restart`, `_machine_halt`, and `pm_power_off`.
- `mips_reboot_setup()` installs those callbacks at `arch_initcall` time.

## Control Flow
- Restart disables local IRQs, writes reboot 'magic' values into boot registers, resets the boot vector, then arms the watchdog with enable, clock-divide, and reload bits so the hardware forces a reset.
- Halt and power-off simply disable IRQs and fall into `unreachable()`, reflecting that Falcon lacks a richer software-off implementation here.
- The initcall publishes these routines to generic MIPS reboot infrastructure.

## Dependencies
- Depends on low-level MMIO helpers from `lantiq_soc.h`, reboot callback globals from `<asm/reboot.h>`, and PM core wiring through `pm_power_off`.

## Integration Points
- Supplies the SoC-specific restart path used by generic kernel reboot requests on Falcon hardware.
- The exported `ltq_boot_select()` gives other platform code a stable boot-source answer even though it is hard-coded.

## Risks
- Any mistake in the watchdog or boot-magic sequence can turn reboot into a hang, which is especially painful on headless network appliances.
- The halt/power-off stubs intentionally never return, so there is no graceful fallback if the hardware does not actually power down.

## Test/Build Signals
- The main signal is whether `reboot`, `halt`, and power-off requests follow the expected hardware behavior.
- Successful callback registration is implied by the `arch_initcall` completing during boot.
