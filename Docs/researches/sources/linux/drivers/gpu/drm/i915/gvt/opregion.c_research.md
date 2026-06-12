# Research: sources/linux/drivers/gpu/drm/i915/gvt/opregion.c

## Purpose
This file emulates the Intel graphics OpRegion for a vGPU. It allocates a virtual OpRegion, generates a minimal virtual VBT for guest display discovery, records the guest OpRegion GPA, and emulates a narrow subset of SWSCI OpRegion requests.

## Important APIs/Data Structures
- `struct opregion_header` models the guest-visible OpRegion header.
- `struct bdb_data_header`, `struct efp_child_device_config`, and `struct vbt` build the virtual VBT/BDB payload.
- `virt_vbt_generation()` creates a four-port DP-oriented VBT with general features, child device entries, and no LVDS driver feature.
- `intel_vgpu_init_opregion()` allocates and populates the per-vGPU OpRegion buffer.
- `intel_vgpu_opregion_base_write_handler()` records guest GFNs for the OpRegion pages.
- `intel_vgpu_emulate_opregion_request()` handles SWSCI-triggered guest OpRegion requests.
- `intel_vgpu_clean_opregion()` frees the virtual OpRegion allocation.

## Control Flow
Initialization allocates two pages, writes the OpRegion signature/header, marks only the VBT mailbox present, forces the CLID/LID field to an open state, generates a virtual VBT, and copies it at the VBT offset. When the guest writes the OpRegion base, the handler records the two page frame numbers.

For SWSCI emulation, the code computes SCIC and PARM GPAs from the recorded OpRegion GFN, reads both values from guest memory, rejects SMI services, ignores non-rising trigger transitions, decodes function/subfunction fields, and only supports capability-query style requests. Supported capability queries return zeroed SCIC/PARM. Unsupported runtime services clear the exit status bits to report generic failure, then write SCIC/PARM back to guest memory.

## Dependencies
The implementation depends on ACPI headers, GVT state, i915 driver types, register constants from `reg.h`, and private Intel VBT definitions. It uses GVT guest-memory read/write helpers and is exposed to VFIO by `kvmgt.c`.

## Integration Points
- `kvmgt.c` exposes the allocated OpRegion through a VFIO vendor region.
- PCI config emulation calls the base write handler when the guest programs `INTEL_GVT_PCI_OPREGION`.
- SWSCI config handling calls `intel_vgpu_emulate_opregion_request()` when the guest toggles `INTEL_GVT_PCI_SWSCI`.
- EDID/display emulation depends on the virtual VBT being plausible enough for guest driver initialization.

## Risks
The VBT is hardcoded and intentionally narrow, so guest drivers expecting platform-specific VBT details may behave differently. SWSCI support only handles capability queries; runtime services are reported unsupported. Correct behavior depends on the guest programming the OpRegion base before issuing SWSCI requests. Packed structures and version-specific child-device layout must match guest parser expectations.

## Test/Build Signals
Build coverage checks VBT structure names and OpRegion constants. Runtime signals include successful VFIO OpRegion region read, guest driver detection of the virtual VBT, SWSCI capability-query completion, and lack of guest display initialization failures related to OpRegion parsing.
