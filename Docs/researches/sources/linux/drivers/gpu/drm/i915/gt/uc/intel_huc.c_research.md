# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/intel_huc.c

## Purpose

This file manages HuC firmware state and authentication policy for i915. HuC is a media microcontroller used by userspace media workloads, while the kernel is responsible for firmware loading, authentication status tracking, delayed GSC/PXP loading coordination, and user-visible status reporting.

## Important APIs/Data Structures

Public functions include `intel_huc_init_early`, `intel_huc_init`, `intel_huc_fini`, `intel_huc_fini_late`, `intel_huc_sanitize`, `intel_huc_auth`, `intel_huc_wait_for_auth_complete`, `intel_huc_is_authenticated`, `intel_huc_check_status`, `intel_huc_update_auth_status`, `intel_huc_register_gsc_notifier`, `intel_huc_unregister_gsc_notifier`, and `intel_huc_load_status`.

The file uses `struct intel_huc` fields from `intel_huc.h`: generic `intel_uc_fw fw`, authentication status register descriptors, delayed-load fence/timer/notifier state, optional GSCCS HECI packet VMA, and `loaded_via_gsc`. `enum intel_huc_authentication_type` distinguishes GuC and GSC auth. `enum intel_huc_delayed_load_status` tracks asynchronous DG2-style GSC/PXP binding.

## Control Flow

Early init initializes generic firmware metadata, creates a completed delayed-load fence, rejects unsupported VCS-less platforms, and selects the registers/masks used to test GuC and GSC authentication. The normal init path checks whether hardware requires GSC loading, validates whether the firmware blob matches that mode, allocates a HECI packet for GSCCS auth when needed, initializes generic firmware storage, and marks the firmware loadable.

Delayed GSC loading is driven by a bus notifier and a high-resolution timer. When the MEI GSC driver binds, the code transitions from waiting on GSC to waiting on PXP; failures or timeout complete the fence with an error state. Authentication either sends a GuC auth action with the RSA offset or calls the GSCCS auth helper, then polls the platform-specific status register. Status reporting distinguishes unsupported, disabled, missing, init failure, load failure, clear-media-only authentication, and full authentication.

## Dependencies

The file depends on GT/RPS helpers, uncore register reads, GuC auth, HuC firmware helpers, HuC print wrappers, PXP command definitions, MEI/GSC bus notifier infrastructure, Linux notifier/hrtimer/device APIs, and i915 software fences.

## Integration Points

`intel_uc.c` initializes, uploads, authenticates, and finalizes HuC as part of the unified uC lifecycle. `intel_huc_fw.c` provides upload and GSCCS/GSC authentication helpers. `intel_huc_debugfs.c` calls `intel_huc_load_status`. Userspace-visible status is returned through the same semantics expected by the i915 HuC status getparam.

## Risks

Mode detection is platform-sensitive: using a legacy blob where GSC loading is required, or a GSC-enabled blob without a DMA subimage where DMA loading is required, fails initialization. The delayed-load fence must complete on all notifier, timeout, unregister, and sanitize paths to avoid stalling submissions. Authentication polling is frequency-sensitive and can time out under extreme throttling or firmware/IFWI issues.

## Test/Build Signals

Build signals include availability of MEI/PXP config symbols and GSCCS support. Runtime signals include HuC auth logs, timeout notices for MEI GSC/PXP, firmware status transitions, `huc_info` debugfs output, and correct `I915_PARAM_HUC_STATUS` values for unsupported, disabled, partial, and fully authenticated cases.
