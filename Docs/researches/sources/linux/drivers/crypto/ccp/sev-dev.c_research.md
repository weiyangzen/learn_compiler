# Research: sources/linux/drivers/crypto/ccp/sev-dev.c

## Purpose
Implements the SEV/SEV-ES/SEV-SNP firmware control plane for the PSP driver. This is the main command engine, userspace ioctl surface (`/dev/sev`), SNP page-state manager, firmware update path, platform init/shutdown logic, and TIO/TSM bootstrap point.

## Important APIs/Data Structures
- `sev_do_cmd()` and `__sev_do_cmd_locked()` are the central SEV command submission APIs used both internally and by exported helper functions.
- `struct sev_device` holds command buffers, waitqueue state, cached API/build/platform status, SNP feature info, TSM/TIO state, and the miscdevice reference.
- `sev_cmd_buffer_len()` defines the supported firmware command-buffer layouts and delegates TIO sizes to `sev_tio_cmd_buffer_len()`.
- SNP support centers on helpers like `snp_reclaim_pages()`, `rmp_mark_pages_firmware()`, `snp_alloc_hv_fixed_pages()`, and `__sev_snp_init_locked()`.
- Userspace helpers such as `sev_ioctl_do_platform_status()`, `sev_ioctl_do_pek_csr()`, `sev_ioctl_do_pdh_export()`, `sev_ioctl_do_snp_commit()`, and `sev_ioctl_do_snp_vlek_load()` implement individual ioctl subcommands.

## Control Flow
- `sev_dev_init()` allocates the SEV device, allocates a two-page command-buffer area (primary plus backup for the one allowed nested firmware call), binds vdata, registers an SEV IRQ callback with PSP, initializes `/dev/sev`, caches API/platform status, optionally updates firmware, and may initialize the platform on probe.
- `__sev_do_cmd_locked()` copies caller data into a physically contiguous scratch buffer, applies SNP-era legacy-command handling if needed, writes command-buffer addresses to MMIO, triggers the firmware command, waits for completion via interrupt or polling, copies results back, and restores page states/bounce buffers.
- Platform lifecycle is split between legacy SEV init/shutdown and SNP init/shutdown. `_sev_platform_init_locked()` may perform SNP init first, then legacy `INIT`/`INIT_EX` depending on policy and kernel role. Shutdown logic handles DF_FLUSH retries, IOMMU shutdown, HV_FIXED tracking, and panic-specific constraints.
- The ioctl path accepts only `SEV_ISSUE_CMD`, deserializes `struct sev_issue_cmd`, locks `sev_cmd_mutex`, dispatches per-command handlers, and writes back updated status/error/length fields.

## Dependencies
- Depends on PSP core mailbox/IRQ setup from `psp-dev.c`.
- Uses architecture-specific SEV/SNP helpers from `asm/sev.h`, `asm/sev-common.h`, RMP transition helpers, IOMMU SNP shutdown, cache-flush helpers, and crash/panic infrastructure.
- Integrates optional TIO/TSM support through `sev_tsm_init_locked()` and `sev_tio_cmd_buffer_len()`.

## Integration Points
- Exports high-level helpers such as `sev_platform_init()`, `sev_platform_status()`, `sev_guest_activate()`, and `sev_guest_df_flush()` for use by the virtualization stack.
- Owns the `/dev/sev` misc device used by userspace management tooling.
- Coordinates with PSP master-device routing, SEV IRQ delivery, SNP memory ownership, optional INIT_EX NV persistence, and firmware file loading from `amd/*.sbin` blobs.

## Risks
- This file is stateful and security-critical: page-state transitions, bounce-buffer handling, nested command-buffer use, and firmware status recovery all must remain correct across errors.
- Many behaviors depend on firmware API version, boot mode, and SNP state; regressions can be highly platform-specific.
- Some shutdown and panic paths intentionally leak pages when reclaim fails because safety is prioritized over cleanup.
- The ioctl surface mixes read-only and write-required flows, making permission and state-transition mistakes security-sensitive.

## Test/Build Signals
- Module parameters (`psp_cmd_timeout`, `psp_probe_timeout`, `init_ex_path`, `psp_init_on_probe`, `tio`) are strong runtime configuration knobs that affect behavior substantially.
- Runtime observability includes `/dev/sev`, firmware/API version logs, DF_FLUSH and shutdown error logs, and optional firmware download traces.
- Build/runtime coverage should include legacy SEV commands, SNP init/shutdown, nested reclaim paths, ioctl size-query flows, and resume/panic-adjacent behavior where practical.
