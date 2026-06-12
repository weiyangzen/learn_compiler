# Research: sources/linux/drivers/gpu/drm/tegra/submit.h

## Purpose
This header declares the per-submit mapping bookkeeping used by Tegra DRM job submission and exposes the firewall validation entry point used to vet copied gather command streams.

## Important APIs/Data Structures
- `struct tegra_drm_used_mapping` stores a referenced `struct tegra_drm_mapping` plus the submit buffer flags associated with that mapping.
- `struct tegra_drm_submit_data` stores the dynamically allocated array of used mappings and its count for a submitted job.
- `tegra_drm_fw_validate()` validates a range of gather words for a client, tracks mappings used by the submit, and updates the current job class.

## Control Flow
The header has no executable control flow. `submit.c` fills `tegra_drm_submit_data` during relocation processing, passes it to the firewall while adding gathers, assigns it to `host1x_job.user_data`, and releases its mapping references from the job release callback.

## Dependencies
It depends on declarations from local Tegra DRM headers for `struct tegra_drm_client` and `struct tegra_drm_mapping`, and on kernel integer types. The firewall implementation is outside this file but is part of the Tegra DRM command-submission path.

## Integration Points
The declarations are shared between the submit code and the firewall validator. The used-mapping list is the bridge between UAPI mapping IDs, firewall address validation, and Host1x job lifetime management.

## Risks
Because the header stores raw mapping pointers, users must hold references for every populated entry and drop them exactly once. `flags` must remain semantically aligned with UAPI submit-buffer flags because the firewall and relocation handling may interpret them. Any signature drift in `tegra_drm_fw_validate()` must be updated across submit and firewall code.

## Test/Build Signals
Build signals include successful compilation of `submit.c` and the firewall implementation with the same prototype. Runtime signals include firewall acceptance of valid gathers, rejection of unauthorized address use, and correct cleanup of every mapping referenced in `tegra_drm_submit_data`.
