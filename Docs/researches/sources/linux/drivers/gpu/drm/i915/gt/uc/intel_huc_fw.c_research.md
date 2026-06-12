# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/intel_huc_fw.c

## Purpose

This file implements HuC firmware upload and GSC/GSCCS authentication helpers. It handles the MTL-style HECI packet exchange for GSC authentication, parses GSC-enabled HuC binary container metadata, supports DG2-style GSC load/auth through PXP, and provides the DMA upload path for legacy or two-step HuC loading.

## Important APIs/Data Structures

The public functions are `intel_huc_fw_auth_via_gsccs`, `intel_huc_fw_get_binary_info`, `intel_huc_fw_load_and_auth_via_gsc`, and `intel_huc_fw_upload`. Internal packed message structures `mtl_huc_auth_msg_in` and `mtl_huc_auth_msg_out` wrap an `intel_gsc_mtl_header` with PXP 4.3 HuC auth input/output payloads.

Binary parsing uses `struct intel_gsc_cpd_header_v2`, `struct intel_gsc_cpd_entry`, `struct intel_gsc_manifest_header`, and CSS validation through `struct uc_css_header`. It records parsed firmware version into `huc_fw->file_selected.ver` and a DMA subimage offset into `huc_fw->dma_start_offset`.

## Control Flow

GSCCS authentication requires an allocated `huc->heci_pkt` VMA. The function maps it, writes an MTL GSC header plus PXP HuC auth command, fills HuC base address and size, submits the packet, retries when the GSC reply reports pending, validates reply size, accepts success or already-loaded status, and unmaps before returning.

GSC binary parsing first validates that the firmware was marked as GSC-headered, checks CPD marker/version/header length and entry table bounds, then scans entries. The `HUCP.man` entry supplies the version; the `huc_fw` entry may identify a legacy CSS-backed payload for DMA loading on two-step platforms.

`intel_huc_fw_load_and_auth_via_gsc` is used when hardware loads HuC through GSC/PXP. It short-circuits if already authenticated, calls `intel_pxp_huc_load_and_auth`, marks transfer status, and waits for GSC authentication. `intel_huc_fw_upload` rejects GSC-loaded mode and otherwise delegates to generic `intel_uc_fw_upload` with destination zero and `HUC_UKERNEL`.

## Dependencies

The file depends on GT and GSC helpers, GSC binary header definitions, GSC HECI command submission, HuC core state, HuC print macros, generic i915 firmware object/VMA mapping helpers, and PXP HuC command interfaces.

## Integration Points

`intel_huc.c` calls the GSCCS auth helper from `intel_huc_auth` and uses upload mode decisions from `intel_huc_is_loaded_by_gsc`. `intel_uc.c` calls `intel_huc_fw_upload` during uC hardware init before GuC firmware upload. Generic uC firmware fetch code calls `intel_huc_fw_get_binary_info` when a GSC-enabled HuC blob needs parsing.

## Risks

HECI packet layout, reply length, pending-message retry count, and status-code interpretation are firmware ABI-sensitive. Binary parsing must validate offsets and sizes before using embedded entries. A missing `huc_fw` DMA subimage on platforms that need DMA loading causes later init failure. Mapping and unmapping the packet object must stay balanced across all error paths.

## Test/Build Signals

Build signals include PXP 4.3 command definitions and GSC helper availability. Runtime signals include GSC auth errors, invalid reply length logs, CPD parse errors, successful firmware version extraction, HuC status transitions to transferred/running, and successful DMA upload or expected `-ENODEV` in GSC-loaded mode.
