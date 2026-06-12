# Research: sources/linux/drivers/accel/amdxdna/amdxdna_pm.c

## Purpose
- Provides the generic runtime and system PM wrapper for AMD XDNA devices, translating Linux PM callbacks and refcounting into backend suspend or resume operations under `dev_lock`.

## Important APIs/Data Structures
- PM callbacks: `amdxdna_pm_suspend()`, `amdxdna_pm_resume()`.
- Ref helpers: `amdxdna_pm_resume_get()`, `amdxdna_pm_suspend_put()`.
- Setup and teardown: `amdxdna_pm_init()`, `amdxdna_pm_fini()`.

## Control Flow
- Suspend or resume PM callbacks grab `dev_lock` and call the optional backend `ops->suspend` or `ops->resume`.
- `amdxdna_pm_resume_get()` uses `pm_runtime_resume_and_get()` and explicitly forces the device back to suspended state on error.
- `amdxdna_pm_init()` marks the device active, enables autosuspend with a fixed 5-second delay, allows runtime PM, and drops the initial usage count.
- `amdxdna_pm_fini()` prevents further runtime suspension by forbidding PM after acquiring a no-resume reference.

## Dependencies
- Depends on backend PM methods declared in `amdxdna_pci_drv.h`.
- Called from the PCI driver and from command or query paths that need a live device.

## Integration Points
- Sits between Linux PM core and the AIE2 backend’s hardware stop or start implementation.
- The AIE2 PM policy layer in `aie2_pm.c` uses `amdxdna_pm_resume_get_locked()` from the header wrapper built on these functions.

## Risks
- PM reference leaks would keep the accelerator permanently awake or permanently suspended.
- Forcing `pm_runtime_set_suspended()` on resume errors is pragmatic but assumes the backend did not partially resume hardware.

## Test/Build Signals
- Build signals: PM callbacks register cleanly and link against backend suspend or resume hooks.
- Runtime signals: autosuspend after idle, successful resume before command submission or info queries, and clean system-sleep transitions.
