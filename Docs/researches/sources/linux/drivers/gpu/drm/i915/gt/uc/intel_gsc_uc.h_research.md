# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/intel_gsc_uc.h

## Purpose
This header defines the `intel_gsc_uc` state container and public lifecycle/status helpers for the GSC microcontroller.

## Important APIs/Data Structures
`struct intel_gsc_uc` contains firmware metadata, pinned context, local VMA and mapping, release/security version, ordered workqueue state, proxy component/channel fields, and action bits. Macros define `GSC_ACTION_FW_LOAD` and `GSC_ACTION_SW_PROXY`. Inline helpers report supported/wanted/used firmware status.

## Control Flow
The header has inline status checks only: support, wanted, and used are derived from `intel_uc_fw` status. Other lifecycle flow is implemented in `intel_gsc_uc.c`.

## Dependencies
It includes `intel_uc_fw.h` and `intel_gsc_uc_heci_cmd_submit.h`, and forward declares DRM/i915 and proxy-related types.

## Integration Points
The structure is embedded in GT UC state and is shared by firmware upload, proxy handling, debugfs/status, interrupt, and HuC authentication paths.

## Risks
The struct mixes worker, proxy, firmware, and memory lifetime state, so locking and teardown order are important. Inline status helpers depend entirely on generic UC firmware status transitions being accurate.

## Test/Build Signals
Build signal is type availability for GSC modules. Runtime signals include correct `intel_gsc_uc_is_*()` decisions as firmware status changes.
