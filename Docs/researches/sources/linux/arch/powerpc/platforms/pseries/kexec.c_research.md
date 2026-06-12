# Research: sources/linux/arch/powerpc/platforms/pseries/kexec.c

## Purpose
Handles per-CPU pSeries teardown during kexec or crash shutdown, with emphasis on unregistering hypervisor-managed per-CPU structures and shutting down the interrupt controller backend.

## Important APIs/data structures
- Main entry point: `pseries_kexec_cpu_down(int crash_shutdown, int secondary)`.
- Hypervisor teardown helpers: `unregister_dtl()`, `unregister_slb_shadow()`, `unregister_vpa()`.
- CPU identity helpers: `smp_processor_id()`, `hard_smp_processor_id()`, `get_lppaca()`.
- Interrupt-controller hooks: `xive_enabled()`, `xive_teardown_cpu()`, `xive_shutdown()`, `xics_kexec_teardown_cpu()`.

## Control flow
- `pseries_kexec_cpu_down()` first checks whether the system is SPLPAR and not in crash shutdown.
- In the non-crash SPLPAR path it conditionally deregisters the dispatch trace log if `dtl_enable_mask` shows it was enabled, then unregisters the SLB shadow buffer and VPA.
- Each deregistration failure is logged but not retried.
- After hypervisor structure teardown, the function tears down interrupt state:
  - for XIVE, always tears down the current CPU and additionally shuts the global controller down for the primary CPU;
  - otherwise delegates to XICS teardown.

## Dependencies
- pSeries SPLPAR support from `lpar.c` and related hypervisor registration APIs.
- Interrupt controller implementations in XIVE and XICS code.
- Firmware feature detection via `firmware_has_feature(FW_FEATURE_SPLPAR)`.

## Integration points
- Called from the kexec/shutdown path to leave the hypervisor with fewer stale per-CPU registrations.
- Depends on the registration lifecycle established by `vpa_init()` / DTL setup in `lpar.c`.
- Coordinates with interrupt-controller-specific shutdown logic.

## Risks
- The crash path deliberately avoids hypervisor calls, so a crash kexec may leave hypervisor-side registrations in place.
- Failures are only logged, which keeps shutdown progressing but can leave stale DTL/SLB/VPA state behind.
- Ordering matters: interrupt teardown happens after SPLPAR deregistration, so later users must not depend on those facilities.

## Test/build signals
- Very small file with no private state, so build coverage is mostly link-time integration against SPLPAR and XIVE/XICS symbols.
- Runtime signal is the presence or absence of warning logs during kexec on SPLPAR systems.
