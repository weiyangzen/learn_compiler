# Research: sources/linux/arch/mips/loongson2ef/lemote-2f/reset.c

## Purpose
- Implements Lemote 2F-family reboot and shutdown sequences for desktops, notebooks, and NAS variants.

## Important APIs/Data Structures
- `reset_cpu()` forces the CPU back to full speed before any restart or shutdown path.
- `fl2f_reboot()` uses the CS5536 soft-reset MSR; `fl2f_shutdown()` drives a CS5536 GPIO line low.
- `ml2f_reboot()` and `yl2f89_reboot()` reset through the EC, while `ml2f_shutdown()` and `yl2f89_shutdown()` use notebook-specific EC/GPIO poweroff sequences.

## Control Flow
- The exported `mach_prepare_reboot()` and `mach_prepare_shutdown()` switch on `mips_machtype` and choose the correct hardware sequence for each board family member.

## Dependencies
- Relies on Loongson MMIO registers, CS5536 MSRs and GPIO registers, and EC accessors from `ec_kb3310b.c`.

## Integration Points
- Provides the concrete board hooks consumed by the shared reset framework in `common/reset.c`.

## Risks
- Each path is hardware-specific and timing-sensitive; the comments already note interaction problems with power management and some network hardware during reset.

## Test/Build Signals
- The important runtime checks are successful reboot and shutdown on each supported sub-board, especially across suspend-enabled kernels.
