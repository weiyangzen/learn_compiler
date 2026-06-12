# Research: sources/linux/arch/powerpc/platforms/44x/cpm.c

## Purpose
Implements Clock and Power Management support for PPC4xx parts with a CPM controller. It provides idle-mode selection, optional sysfs control, and suspend/standby entry using DCR-programmed power domains.

## Important APIs/Data Structures
- `struct cpm`: stores mapped DCR host, register ordering, and masks for unused/doze/standby/suspend units.
- `idle_mode[]`: tracks enabled idle policy (`wait` or `doze`).
- `cpm_set()`, `cpm_idle_wait()`, `cpm_idle_sleep()`: core low-level power-state helpers.
- `cpm_suspend_ops`: suspend callbacks registered with the PM core.

## Control Flow
- `cpm_init()` locates `"ibm,cpm"` in the device tree, maps DCRs, infers register ordering, loads power masks from properties, disables permanently unused units, installs `ppc_md.power_save`, exposes a sysfs `idle` selector when doze is available, and registers suspend ops when standby or suspend masks exist.
- Runtime idle enters either plain wait or a CPM-assisted doze path.
- Suspend disables decrementer interrupts, enters the selected sleep state, then restores the timer configuration.
- `powersave=off` disables CPM-managed idle setup.

## Dependencies
- DCR mapping helpers, device-tree properties, suspend core, CPU sysfs device, and machine descriptor hook `ppc_md.power_save`.

## Integration Points
- Replaces `idle.c` when `CONFIG_PPC4xx_CPM=y`.
- Exposes a user-tunable idle policy through CPU sysfs.
- Coordinates with platform suspend infrastructure.

## Risks
- Register-order autodetection is property-based; wrong DT values corrupt power-state programming.
- Direct MSR manipulation and DCR power gating are hardware-sensitive.
- `powersave=off` changes behavior globally and can mask CPM issues.

## Test/Build Signals
- Build signal is `cpm.o` replacing `idle.o` under kbuild.
- Runtime signals include presence of the CPU `idle` sysfs file, successful standby/suspend entry, and expected power-save behavior.
