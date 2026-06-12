# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/intel_gsc_fw.c

## Purpose
This file handles GSC firmware status checks, binary-version parsing, firmware image upload through the GSC engine, initialization wait, and compatibility-version query.

## Important APIs/Data Structures
Public functions include `intel_gsc_fw_get_binary_info()`, `intel_gsc_uc_fw_upload()`, `intel_gsc_uc_fw_init_done()`, `intel_gsc_uc_fw_proxy_init_done()`, and `intel_gsc_uc_fw_proxy_get_status()`. Internal structures describe MKHI compatibility-version request/reply payloads.

## Control Flow
Firmware parsing validates the layout pointer block, boot partition, BPDT signature, RBE entry, CPD marker, CPD entries, and manifest before copying release/security versions and applying platform minimums. Upload sanitizes firmware status, verifies GSC is in reset, copies the image to the dedicated local VMA, emits a `GSC_FW_LOAD` request on the pinned GSC context, waits for init-complete, queries compatibility over HECI, checks file version, then marks firmware transferred.

## Dependencies
It depends on GSC binary header definitions, i915 GEM mapping, engine request/ring emission, HECI firmware status registers, runtime PM, GuC write barriers, and HECI command submission helpers.

## Integration Points
`intel_gsc_uc.c` calls the upload path from its ordered worker. The proxy path uses proxy-init status helpers. Firmware selection code calls the binary parser to populate version metadata.

## Risks
Firmware data is externally supplied and must be bounds-checked at every offset. Upload requires stolen/local memory and a working GSC context. Compatibility or proxy init failures leave firmware not fully usable even when the raw load command succeeded.

## Test/Build Signals
Build signal is successful linkage with GSC UC code. Runtime signals include `Loaded GSC firmware ...` logs, HECI init-complete status, compatibility version 1.0 acceptance, or load-failed firmware status with detailed parser/upload errors.
