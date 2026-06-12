# Research: sources/linux/drivers/gpu/drm/xe/xe_sriov_vf_ccs.h

## Purpose
Declares VF CCS migration helpers and the readiness predicate used by BO, resume, and debug code.

## Important APIs/Data Structures
The header exposes init, attach/detach, context registration, rebase, print, and BB-address update helpers. `xe_sriov_vf_ccs_ready()` checks `xe->sriov.vf.ccs.initialized`, and `IS_VF_CCS_READY(xe)` combines SR-IOV VF mode with that readiness.

## Control Flow
Callers guard CCS operations with `IS_VF_CCS_READY()` before touching VF CCS contexts or BO CCS command storage.

## Dependencies
Includes device types, SR-IOV helpers, and VF CCS type definitions; forward-declares `drm_printer`, `xe_device`, and `xe_bo`.

## Integration Points
Used by VF init, BO migration/CCS paths, runtime resume, and VF debugfs output.

## Risks
The readiness macro evaluates its argument once but asserts VF mode inside the inline helper; misuse on PF or uninitialized devices can trip assertions.

## Test/Build Signals
Compile coverage requires CCS implementation and BO users. Runtime tests should verify all CCS hooks no-op or skip when not ready.
