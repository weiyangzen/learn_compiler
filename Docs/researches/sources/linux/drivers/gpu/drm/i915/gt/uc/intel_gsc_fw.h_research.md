# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/intel_gsc_fw.h

## Purpose
This header exposes the GSC firmware parser, upload, and status helper interface.

## Important APIs/Data Structures
It forward declares `struct intel_gsc_uc`, `struct intel_uc_fw`, and `struct intel_uncore`, then declares binary info parsing, upload, firmware init status, proxy init status, and proxy status query functions.

## Control Flow
There is no executable flow. It defines the call surface used by GSC UC orchestration and firmware selection code.

## Dependencies
The declarations depend on the GSC UC and generic UC firmware types, with implementation details in `intel_gsc_fw.c`.

## Integration Points
`intel_gsc_uc.c` uses upload/status calls. Proxy code and user-facing status paths use proxy status helpers.

## Risks
Callers need to distinguish raw firmware init-complete from proxy-init/running status, because GSC is not fully operational until proxy setup completes.

## Test/Build Signals
Build success confirms header/implementation consistency. Runtime signals are reported by the implementation and GSC UC status dumps.
