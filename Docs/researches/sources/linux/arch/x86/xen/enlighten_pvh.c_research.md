# Research: sources/linux/arch/x86/xen/enlighten_pvh.c

## Purpose
Adds x86 Xen PVH-specific boot handling, especially Dom0-oriented setup around memory maps, extra reserved memory, GSI setup, console/VGA discovery, and disabling native idle/frequency drivers when Xen owns those policies.

## Important APIs/Data Structures
- Global `bool xen_pvh`.
- `xen_pvh_setup_gsi()`: Dom0 helper for `PHYSDEVOP_setup_gsi`.
- `pvh_reserve_extra_memory()`: converts selected E820 `UNUSABLE` ranges into reserved RAM for foreign/grant mappings.
- `xen_pvh_init(struct boot_params *)`: primary PVH boot initializer.
- `mem_map_via_hcall()`: fetches the E820 memory map through `XENMEM_memory_map`.

## Control Flow
`xen_pvh_init()` marks the boot as PVH/HVM-domain based, records start flags, installs PVH-specific OEM hooks, and initializes Xen EFI. For initial domains it also queries and initializes the Dom0 console/VGA state. Later `pvh_arch_setup()` reserves extra memory for balloon/foreign mapping safety and, in Dom0, disables cpuidle/cpufreq plus installs preferred Xen consoles and default idle behavior.

## Dependencies
- Xen memory/platform/physdev hypercalls and Xen PVH start information.
- Generic x86 boot parameters, E820 handling, ACPI, console, cpuidle, and cpufreq APIs.

## Integration Points
- Selected only when PVH support is enabled and detected.
- Shares console, EFI, and extra-memory bookkeeping with common Xen code in `enlighten.c` and `efi.c`.
- Dom0 GSI setup is exported for interrupt configuration consumers.

## Risks
- The extra-memory reservation path rewrites E820 entries in place and depends on available table space for splits.
- Dom0-specific driver disablement is policy-heavy but necessary because native ACPI drivers would mis-handle Xen-owned power management.
- Failure in `mem_map_via_hcall()` is fatal and leads to `BUG()`.

## Test/Build Signals
- Built under `CONFIG_XEN_PVH`, with some functionality additionally gated by `CONFIG_XEN_DOM0`.
- Exported `xen_pvh_setup_gsi()` and the visible `xen_pvh` flag are the main runtime-facing signals.
- Successful PVH boot, especially Dom0 memory-map and console initialization, is the key integration test.
