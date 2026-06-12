# Research: sources/linux/arch/powerpc/platforms/powermac/setup.c

## Purpose
This file is the main PowerMac machine-setup unit. It handles early and late boot initialization, machine identification display, root-device selection heuristics, restart/poweroff paths, OF platform-device declaration, and registration of the `define_machine(powermac)` behavior through initcalls and machine hooks.

## Important APIs and Data Structures
- Global state: `pmac_newworld`, `sys_ctrler`, `current_root_goodness`, and `has_l2cache`.
- Boot/setup functions: `pmac_init`, `pmac_setup_arch`, `pmac_late_init`, `pmac_probe`.
- User-visible information helper: `pmac_show_cpuinfo`.
- Root selection helper: `note_bootable_part`.
- Power control helpers: `pmac_restart`, `pmac_power_off`, `pmac_halt`, plus CUDA-specific wrappers when configured.
- Device publication hooks: `pmac_declare_of_platform_devices` and serial-console detection in `check_pmac_serial_console`.

## Control Flow
Early machine init begins in `pmac_init`, which enables optional early debug output, calls `pmac_feature_init`, sets up debug backends, initializes DART on PPC64, and triggers early SMP setup if enabled. `pmac_setup_arch` then derives `loops_per_jiffy` from CPU clock properties, detects NewWorld machines via interrupt-controller presence, runs chipset-specific cache setup on PPC32, probes CUDA/PMU/SMU presence, optionally initializes NVRAM, and establishes a default root device. Later init clears the `initializing` flag so `note_bootable_part` stops changing `ROOT_DEV`. Runtime power control dispatches reset or shutdown requests through the detected system controller.

## Dependencies
- Broad use of OF APIs, PowerMac feature control, NVRAM, PCI, IOMMU, ADB/CUDA/PMU/SMU support, and machine descriptor infrastructure.
- PPC32-only cache helpers (`ohare_init`, `l2cr_init`) depend on chipset registers and CPU features.
- Device publication depends on OF node names/types such as `valkyrie`, `platinum`, `smu`, and `fcu`.

## Integration Points
- Calls into `feature.c` very early through `pmac_feature_init()`.
- Invokes `pmac_nvram_init()` when NVRAM support is enabled and uses declarations from `pmac.h` across time/PCI/interrupt subsystems.
- Exposes restart, poweroff, halt, and root-selection behavior to the wider architecture via the machine definition.
- Creates OF platform devices for display, SMU, and thermal-related nodes so later drivers can bind.

## Risks
- Early boot ordering is critical: feature probing, SMP setup, console choice, and root-device heuristics all run before the system is fully initialized.
- There are several firmware-specific assumptions, such as using interrupt-controller presence to infer NewWorld and hard-coded root defaults on PPC32.
- Power-control paths spin forever after issuing CUDA/PMU/SMU commands; any controller mismatch leaves the machine hung in place.

## Test/Build Signals
- Several initcall stages are present: `machine_late_initcall`, `machine_device_initcall`, and console-probe hooks.
- Compile-time divergence across `CONFIG_PPC32`, `CONFIG_PPC64`, `CONFIG_ADB_*`, `CONFIG_SMP`, `CONFIG_NVRAM`, and serial-console options is substantial.
- Good runtime signals are correct machine identification in `/proc/cpuinfo`, stable boot-time root selection, creation of expected OF platform devices, and working restart/poweroff behavior.
