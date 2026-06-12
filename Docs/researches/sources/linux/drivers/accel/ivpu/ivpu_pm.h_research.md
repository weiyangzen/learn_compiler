# Research: sources/linux/drivers/accel/ivpu/ivpu_pm.h

## Purpose
`ivpu_pm.h` exports the IVPU power-management and recovery API used across the driver.

## Important APIs/data structures
- Declares lifecycle helpers `ivpu_pm_init()`, `ivpu_pm_enable()`, `ivpu_pm_disable()`, and `ivpu_pm_disable_recovery()`.
- Declares PM callback entrypoints for system suspend/resume and runtime suspend/resume.
- Declares reset callbacks for PCI error handling.
- Declares runtime-PM wrappers `ivpu_rpm_get()` and `ivpu_rpm_put()`.
- Declares recovery/timeouts and duty-cycle throttling helpers: `ivpu_pm_trigger_recovery()`, `ivpu_start_job_timeout_detection()`, `ivpu_stop_job_timeout_detection()`, `ivpu_pm_dct_init()`, `ivpu_pm_dct_enable()`, `ivpu_pm_dct_disable()`, `ivpu_pm_irq_dct_work_fn()`.

## Control flow
- This header acts as the coordination contract for power, recovery, and timeout management rather than implementing flow itself.
- Callers typically bracket hardware interactions with `ivpu_rpm_get()`/`put()`, while device core and PCI layers use the suspend/resume and reset callbacks.
- Recovery-related declarations expose both proactive detection hooks and reactive reset orchestration.

## Dependencies
- Uses forward declarations for `struct ivpu_device`, `struct device`, `struct pci_dev`, and `struct work_struct`.
- The `__must_check` annotation on `ivpu_rpm_get()` makes runtime-PM acquisition failure part of the API contract.

## Integration points
- Job submission, metric streaming, and firmware control paths all use runtime-PM wrappers here.
- MMU/job recovery paths trigger device recovery through this interface.
- PCI and PM core registration point to the callback functions declared here.

## Risks
- Because many modules depend on this header, even small signature changes have broad impact.
- The API exposes both synchronous and asynchronous recovery-related hooks; callers need a correct mental model of which functions only queue work versus performing immediate state transitions.

## Test/build signals
- Build signal: the header is a high-fanout contract for the IVPU driver.
- Validation should confirm that every user of `ivpu_rpm_get()` checks failures and that recovery/timeout hooks are wired into the intended PM and submission paths.
