# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/intel_guc.c

## Purpose
This file implements core GuC lifecycle and communication support: early setup, interrupt control, firmware initialization/finalization, parameter programming, MMIO transport, HuC auth command, suspend handling, GuC-owned memory allocation, self-config KLV commands, status reporting, and write barriers.

## Important APIs/Data Structures
Public APIs include `intel_guc_init_early()`, `intel_guc_init_late()`, `intel_guc_init_send_regs()`, `intel_guc_write_params()`, `intel_guc_init()`, `intel_guc_fini()`, `intel_guc_send_mmio()`, `intel_guc_auth_huc()`, `intel_guc_suspend()`, `intel_guc_allocate_vma()`, `intel_guc_allocate_and_map_vma()`, `intel_guc_self_cfg32/64()`, `intel_guc_load_status()`, and `intel_guc_write_barrier()`.

## Control Flow
Early init wires firmware, CT, log, submission, SLPC, RC, interrupt callbacks, send registers, and crash-worker state. Full init creates firmware/log/capture/ADS/CT/submission/SLPC resources, computes startup parameters, and marks firmware loadable. MMIO send serializes through `send_mutex`, writes HXG request dwords to scratch registers, notifies GuC, waits for a GuC-origin response, handles busy/retry/failure/success types, and returns either copied response dwords or response data.

## Dependencies
It depends on GT/uncore MMIO, interrupt helpers, GuC CT/log/capture/ADS/submission/SLPC modules, firmware status helpers, i915 GEM object/VMA allocation, runtime PM, and GuC ABI headers.

## Integration Points
This is the central GuC service layer used by HuC auth, submission, power management, CT setup, ADS setup, GSC helpers, debug/status dumping, and TLB invalidation code declared elsewhere.

## Risks
MMIO protocol timeouts or unexpected response types can leave initialization incomplete. GuC memory must avoid reserved GGTT ranges and use correct coherency on LMEM/media GT. Crash notifications can wedge the GT after repeated dead-GuC events.

## Test/Build Signals
Build signal is successful integration of all GuC modules. Runtime signals include loadable firmware status, initialized ADS/CT/log resources, successful self-config responses, clean suspend teardown, and useful GuC status/scratch dumps.
