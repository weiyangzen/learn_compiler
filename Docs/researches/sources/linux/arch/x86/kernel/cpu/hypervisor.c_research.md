# Research: sources/linux/arch/x86/kernel/cpu/hypervisor.c

## Purpose
This file provides the common hypervisor detection and dispatch layer for x86 guests. It selects the best matching hypervisor backend, copies its init/runtime hooks into global x86 platform tables, and exposes the detected hypervisor type.

## Important APIs/data structures
- `hypervisors[]`: ordered table of `struct hypervisor_x86` providers compiled into the kernel.
- `detect_hypervisor_vendor()`: scans providers and picks the highest-priority match based on each backend’s `detect()` result.
- `init_hypervisor_platform()`: installs hypervisor hooks into `x86_init.hyper` and `x86_platform.hyper`.
- `enum x86_hypervisor_type x86_hyper_type`: exported global describing the chosen hypervisor.
- Early param `nopv`: disables paravirtualized backends unless they explicitly opt out through `ignore_nopv`.

## Control flow
At early boot, `parse_nopv()` can mark paravirtualization disabled. `init_hypervisor_platform()` then calls `detect_hypervisor_vendor()`, which iterates the compiled hypervisor table, skips backends blocked by `nopv`, queries each backend’s `detect()` priority, and retains the backend with the highest nonzero score. If a hypervisor is found, the code copies non-NULL function pointers from the backend’s `init` and `runtime` substructures into the global x86 dispatch tables, updates `x86_hyper_type`, and invokes `x86_init.hyper.init_platform()`.

## Dependencies
- Backend declarations from `asm/hypervisor.h`.
- Global x86 init/runtime tables in `asm/processor.h`.
- Kconfig options such as `CONFIG_XEN_PV`, `CONFIG_XEN_PVHVM`, `CONFIG_KVM_GUEST`, `CONFIG_ACRN_GUEST`, `CONFIG_BHYVE_GUEST`, and others determining the candidate set.

## Integration points
- Hypervisor-specific subsystems plug in through `struct hypervisor_x86` definitions elsewhere.
- The selected hooks modify low-level boot/platform behavior for timekeeping, memory, interrupts, and paravirtual services.
- `x86_hyper_type` is exported for consumers needing to branch on hypervisor type.

## Risks
- Priority-based selection assumes `detect()` implementations are consistent; an overly broad or high-priority detector could steal control from the intended backend.
- `copy_array()` copies only non-NULL entries, so stale defaults remain in place for unset hooks; that is intended but makes correctness depend on default table initialization.
- The `nopv` parameter changes early platform selection globally and can disable required paravirtual paths if misused.

## Test/build signals
- Build signals: presence of individual hypervisor backends depends on guest-related Kconfig options.
- Runtime signals: boot log line `Hypervisor detected: <name>` and backend-specific behavior after `init_platform()` executes.
