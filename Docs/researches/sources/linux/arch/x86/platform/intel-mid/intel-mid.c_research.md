# Research: sources/linux/arch/x86/platform/intel-mid/intel-mid.c

## Purpose
This file performs early x86 platform setup for Intel MID systems by overriding generic x86 hooks for timers, interrupts, PCI setup, reboot, and poweroff behavior.

## Important APIs/Data Structures
- `x86_intel_mid_early_setup()` is the central entry point invoked during early platform selection.
- `intel_mid_power_off()` and `intel_mid_reboot()` route shutdown/reset through Intel MID power resources and SCU IPC commands.
- `intel_mid_time_init()` and `intel_mid_arch_setup()` customize LAPIC timer usage and regulator constraints.
- `intel_mid_get_nmi_reason()` suppresses bogus NMI source reporting on Moorestown-like hardware.

## Control Flow
- Early setup disables ROM probing and MP-table parsing, swaps in MID-specific timer and PCI hooks, installs a null legacy PIC, and sets reduced-hardware ACPI init to a no-op.
- Poweroff first uses `intel_mid_pwr_power_off()` and then sends a Tangier-compatible SCU cold-off command.
- Reboot uses an SCU cold-reset IPC command.
- `intel_mid_arch_setup()` applies a small CPU-family-specific RTC quirk and then asserts full regulator constraints.

## Dependencies
- Depends on x86 global init vectors in `x86_init`, `x86_platform`, and `machine_ops`.
- Uses Intel SCU IPC and the MID PWRMU helper exported from `pwr.c`.
- Uses CPU family matching through `boot_cpu_data.x86_vfm`.

## Integration Points
- This file is the platform hook layer connecting the generic x86 boot path to Intel MID hardware behavior.
- Its power hooks rely on the PWRMU PCI driver in the same directory.

## Risks
- Early x86 hook replacement is high leverage; a wrong override can break boot, timer bring-up, or reboot on the entire platform.
- The code assumes specific SCU command semantics, especially on Tangier.

## Test/Build Signals
- Built with `CONFIG_X86_INTEL_MID`.
- Runtime evidence comes from successful boot on MID hardware and working reboot/poweroff behavior rather than local self-tests.
