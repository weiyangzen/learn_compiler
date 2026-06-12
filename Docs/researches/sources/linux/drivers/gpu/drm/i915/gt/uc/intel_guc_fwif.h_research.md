# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/intel_guc_fwif.h

## Purpose
`intel_guc_fwif.h` centralizes i915-side GuC firmware interface constants and packed data layouts used by submission, ADS, logging, capture, policy updates, and message transport.

## Important APIs/Data Structures
Important constants cover G2H payload lengths, GuC context ids, GuC engine classes, workqueue item bitfields, GuC control dwords (`GUC_CTL_*`), logging flags, ADS address fields, GT sysinfo keys, GuC engine id packing, SLPC event packing, power states, scheduling policy limits, and GuC log buffer types.

Important structures include `guc_wq_item`, `guc_process_desc_v69`, `guc_sched_wq_desc`, `guc_ctxt_registration_info`, `guc_lrc_desc_v69`, KLV policy structures, `guc_policies`, `guc_mmio_reg`, `guc_mmio_reg_set`, `guc_gt_system_info`, `guc_ads`, `guc_engine_usage`, and `guc_log_buffer_state`. Inline helpers map i915 engine classes to GuC classes and compute max policy timeouts.

## Control Flow
The header has no runtime control flow beyond inline mappings and timeout helpers. It defines the binary contracts that implementation files serialize into GuC-shared memory or H2G/G2H messages.

## Dependencies
It includes Linux bit/compiler/types headers, i915 engine types, and GuC ABI headers for actions, SLPC actions, errors, communication, KLVs, and messages.

## Integration Points
CT, ADS, submission, capture, logging, SLPC, RC, and firmware upload code all rely on these definitions to agree with GuC firmware. `struct guc_ads` ties register capture lists, scheduler policies, GT system info, control data, golden contexts, private data, and workaround KLV pointers into one GuC-visible layout.

## Risks
Packed layout or bitfield drift can break firmware compatibility. Engine-class mappings use `GEM_BUG_ON()` and fixed array sizes, so adding i915 engine classes or GuC classes requires coordinated updates. Log-buffer state uses firmware-owned/read-only and host-owned/read-only fields, making cache coherency and ordering important in users.

## Test/Build Signals
Build-time `BUILD_BUG_ON()` checks validate class mapping sizes and policy timeout bounds. Runtime failures typically surface as GuC command protocol errors, ADS initialization failures, bad logging/capture parsing, or firmware rejecting malformed control data.
