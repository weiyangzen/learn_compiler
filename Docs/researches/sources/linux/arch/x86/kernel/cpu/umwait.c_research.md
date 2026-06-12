# Research: sources/linux/arch/x86/kernel/cpu/umwait.c

## Purpose
This file manages the system-wide `IA32_UMWAIT_CONTROL` MSR for Intel WAITPKG instructions. It provides CPU hotplug handling, suspend/resume restoration, and a sysfs control surface for C0.2 enablement and maximum wait time.

## Important APIs/data structures
- `umwait_control_cached` and `orig_umwait_control_cached`: cached desired and original MSR values.
- `umwait_update_control_msr()`: writes the cached policy to the current CPU.
- CPU hotplug callbacks `umwait_cpu_online()` and `umwait_cpu_offline()`.
- `struct syscore umwait_syscore`: resume-time restoration hook.
- Sysfs attributes `enable_c02` and `max_time` grouped under `umwait_control`.
- `umwait_init()`: feature-gated subsystem initialization.

## Control flow
- `umwait_init()` exits unless `X86_FEATURE_WAITPKG` is present, snapshots the boot MSR value, installs CPU hotplug callbacks, registers syscore resume handling, and creates the sysfs attribute group under the CPU subsystem root.
- Online callbacks disable interrupts and program the global cached value atomically with respect to sysfs updates; offline callbacks restore the original firmware/BIOS value.
- Sysfs stores parse and validate user input under `umwait_lock`, update the cached control word, and broadcast the change to all CPUs with `on_each_cpu()`.
- Resume handling reapplies the cached value on the boot CPU, relying on hotplug callbacks for APs.

## Dependencies
- CPU hotplug, syscore, and suspend frameworks.
- MSR definitions from `asm/msr.h` and WAITPKG feature declarations from `asm/mwait.h`.
- The CPU subsystem device hierarchy for exposing sysfs state.

## Integration points
- Bridges CPU feature detection, PM resume, and CPU online/offline paths.
- Exposes policy through `/sys/devices/system/cpu/umwait_control/{enable_c02,max_time}`.
- Restores firmware defaults when CPUs go offline to avoid leaving altered state behind.

## Risks
- The code is carefully race-aware; incorrect locking or interrupt state would allow a stale cached value to overwrite a newer broadcast update.
- Invalid `max_time` bit patterns must be rejected because reserved bits are architecturally constrained.
- The sysfs interface is best-effort; failure to create it still leaves the default programmed policy active.

## Test/build signals
- Runtime signals include presence of the sysfs group only on WAITPKG-capable systems and persistence of settings across CPU hotplug and resume.
- Build viability depends on CPU hotplug/syscore infrastructure and x86 WAITPKG feature support.
