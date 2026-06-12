# Research: sources/linux/drivers/gpu/drm/xe/xe_huc.c

## Purpose
`xe_huc.c` manages HuC firmware lifecycle for Xe. It initializes HuC firmware metadata, allocates GSC authentication packets when needed, uploads the firmware, authenticates it through GuC or GSC, sanitizes firmware state, and prints HuC status.

## Important APIs/Data Structures
- Public APIs are `xe_huc_init`, `xe_huc_init_post_hwconfig`, `xe_huc_upload`, `xe_huc_auth`, `xe_huc_is_authenticated`, `xe_huc_sanitize`, and `xe_huc_print_info`.
- `struct xe_huc` contains generic uC firmware state and an optional GSC packet BO.
- GSC authentication uses a 2-page `gsc_pkt` BO: input at offset 0 and output at `PXP43_HUC_AUTH_INOUT_SIZE`.
- `huc_auth_modes` maps `XE_HUC_AUTH_VIA_GUC` and `XE_HUC_AUTH_VIA_GSC` to status register, success bit, and name.

## Control Flow
- Init marks firmware type as HuC, rejects unsupported non-media GT placement on newer platforms, initializes generic firmware, skips disabled firmware and SR-IOV VF packet allocation, allocates a GSC auth packet when GSC headers are present, then marks firmware loadable.
- Post-hwconfig init moves the firmware BO to VRAM on discrete GPUs when the firmware is loadable.
- Upload delegates to `xe_uc_fw_upload` with `HUC_UKERNEL`.
- Auth first returns success for non-loadable firmware, then skips re-auth if the selected status bit is already set. It requires the firmware to be loaded, triggers GuC RSA-based auth or GSC packet submission, waits for the selected status bit, and updates firmware status to running or load-fail.
- GSC auth emits a PXP 4.3 HuC auth command inside a GSC HECI packet, submits it through GSCCS, retries while pending, validates reply header, and accepts success or already-authenticated status.
- Print info uses force wake before reading HuC load status.

## Dependencies
- Uses generic uC firmware helpers, BO allocation/mapping, GGTT addresses, GSC packet submission, PXP command ABI, GuC auth, MMIO waits, force wake, GT logging, and SR-IOV checks.
- Register dependencies include HuC load info, GuC registers, and HECI firmware status registers.

## Integration Points
- Called from uC/GT firmware initialization and upload/authentication sequences.
- GSC-auth path depends on `xe_gsc_submit` and the GSCCS engine being available.
- GuC-auth path depends on `xe_guc_auth_huc`.
- Debugfs uses `xe_huc_print_info` to report firmware and hardware authentication status.

## Risks
- HuC placement differs between old integrated platforms and newer media GT platforms; incorrect gating can mark valid HuC unsupported or vice versa.
- GSC auth packet offsets and sizes must match PXP/GSC ABI expectations.
- Authentication success is ultimately verified through MMIO status bits; GSC reply success alone is insufficient.
- The GSC path handles already-authenticated status as non-fatal, relying on the later hardware bit check.
- SR-IOV VF paths skip packet allocation and authentication work, so callers must account for host-managed firmware.

## Test/Build Signals
- Build coverage should include platforms with GuC auth, GSC auth headers, discrete VRAM reinit, and SR-IOV.
- Runtime signals include firmware status transitions to loadable/running, successful upload, GuC or GSC auth completion, MMIO wait success, and `huc_info` debugfs output.
