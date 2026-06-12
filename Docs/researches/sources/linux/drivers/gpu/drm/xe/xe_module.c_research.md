# Research: sources/linux/drivers/gpu/drm/xe/xe_module.c

## Purpose
`xe_module.c` is the Xe kernel module entry point. It defines module parameters, default parameter values, initialization ordering, error unwinding, and module exit ordering.

## Important APIs/Data Structures
The global `struct xe_modparam xe_modparam` stores configurable module policy such as display probing, VRAM BAR sizing, firmware paths, force probe, GuC log level, wedged mode, SVM notifier size, and optional SR-IOV VF limits. Internal `struct init_funcs` pairs init and exit callbacks. The module registers `xe_init()` with `module_init()` and `xe_exit()` with `module_exit()`.

## Control Flow
On load, `xe_init()` iterates `init_funcs` in order: nomodeset check, configfs, hardware fence module, scheduler job module, PCI driver registration, observation sysctl registration, and PM module init. If any init fails, already initialized components are unwound in reverse. On unload, every exit callback is called in reverse order.

## Dependencies
The file depends on Linux module/init support, DRM module helpers, Xe defaults, PCI driver registration, configfs, hardware fences, scheduler jobs, PM, and observation sysctl registration.

## Integration Points
Every Xe device probe enters through the PCI driver registered here. Module parameters are consumed across the driver through `xe_modparam`. Observation sysctl registration connects module lifecycle to `/proc/sys/dev/xe/observation_paranoid`.

## Risks
Initialization order is significant. PCI registration happens before observation sysctl and PM module init in this list, while unwind order only calls exits that were registered in earlier entries. Unsafe module parameters are intentionally mutable/readable according to their permissions and may affect probe or firmware behavior.

## Test/Build Signals
Build signals include optional display and PCI IOV parameter blocks. Runtime load failures log the init function that aborted. Module unload should not leak configfs, fence, scheduler, PCI, observation sysctl, or PM resources.
