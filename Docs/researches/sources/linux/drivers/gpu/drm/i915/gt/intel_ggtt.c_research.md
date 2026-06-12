# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_ggtt.c

## Purpose
`intel_ggtt.c` probes, initializes, updates, suspends, resumes, and releases the global graphics translation table. It provides platform-specific GGTT PTE encoding, aperture mapping, invalidation, VMA bind/unbind operations, optional GPU-assisted GGTT updates, GuC-reserved address ranges, aliasing PPGTT support, and hardware resource setup.

## Important APIs/data structures
Important exports include `i915_ggtt_probe_hw()`, `i915_ggtt_create()`, `i915_ggtt_enable_hw()`, `i915_ggtt_init_hw()`, `i915_init_ggtt()`, `i915_ggtt_suspend_vm()`, `i915_ggtt_suspend()`, `i915_ggtt_resume_vm()`, `i915_ggtt_resume()`, `i915_ggtt_driver_release()`, `i915_ggtt_driver_late_release()`, `intel_ggtt_bind_vma()`, `intel_ggtt_unbind_vma()`, and `intel_ggtt_read_entry()`. Platform hooks are installed into `struct i915_address_space` fields such as `insert_page`, `insert_entries`, `clear_range`, `scratch_range`, `read_entry`, `pte_encode`, and `pte_decode`.

## Control flow
Probe starts with `i915_ggtt_probe_hw()`, which assigns GGTTs to GTs and calls the generation-specific GMCH probe. Gen8+ and gen6/7 probe paths size the GGTT from PCI config, map the GSM page table, set PTE callbacks, choose invalidation strategy, allocate scratch state, and install VMA ops. Hardware initialization sets up the address-space object, mappable WC mapping, MTRR, and fences. `i915_init_ggtt()` reserves guard/error/GuC ranges and clears holes. Bind/unbind calls encode PTE flags and write page entries, optionally using `MI_UPDATE_GTT` through the BCS0 bind context. Suspend clears or evicts mappings while skipping redundant PTE rewrites, and resume repopulates scratch plus bound VMAs, restores GuC mappings, invalidates TLBs, flushes CPU caches if needed, and restores fences.

## Dependencies
The file depends on PCI resources/config, ioremap, stop_machine workarounds, i915 GEM memory objects, scatter-gather iteration, GuC/UC state, GT assignment and PM, ring/request submission for binder updates, vGPU ballooning, GMCH fallback helpers, and fence initialization.

## Integration points
GGTT VMA ops are used by GEM object binding, error capture, GuC firmware placement, display and aperture mappings, aliasing PPGTT, runtime/system suspend, and GT fault handling. Invalidation integrates with GuC TLB invalidation where available.

## Risks
Incorrect PTE encoding or cache mode selection can corrupt address translation. Bind-context updates can fail or wedge, requiring CPU fallback. Suspend/resume must preserve bound state while avoiding stale PTEs. Guard-page, error-capture, and GuC reservations are address-layout sensitive. Platform workarounds such as VT-d serialization and WC mapping selection are easy to regress.

## Test/build signals
Build coverage checks platform macros and callback signatures. Runtime signals include GGTT size logging, scratch setup success, VMA bind/unbind correctness, readback of entries, suspend/resume without stale mappings, GuC firmware placement, VT-d warning paths, and fence restoration.
