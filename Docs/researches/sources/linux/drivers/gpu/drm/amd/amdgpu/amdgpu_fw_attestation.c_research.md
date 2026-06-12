# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_fw_attestation.c

## Purpose
This file exposes PSP-provided firmware attestation records through debugfs for supported discrete AMDGPU devices. It reads a firmware attestation database from VRAM, validates its header cookie, and streams fixed-size records to userspace.

## Important APIs and Data Structures
The public API is `amdgpu_fw_attestation_debugfs_init()`. Internal wire structures are `struct FW_ATT_DB_HEADER` and `struct FW_ATT_RECORD`, with constants for the database cookie, valid-record marker, and 4 KiB maximum table size. The debugfs file uses `amdgpu_fw_attestation_debugfs_ops`.

## Control Flow
Debugfs init checks support: APUs are excluded, MP0 14.0.2/14.0.3 are excluded, and ASICs from Sienna Cichlid onward are allowed. On read, the file validates user buffer size, bounds-checks `*pos`, asks PSP for the attestation records address, converts it to a VRAM offset, validates the header cookie on the first read, reads one record, stops at the first invalid record, copies valid records to userspace, and advances `*pos` by one record.

## Dependencies
The file depends on debugfs, firmware/PSP interfaces, VRAM access helpers, DMA-oriented headers, AMDGPU device/GMC state, IP-version helpers, and uaccess.

## Integration Points
AMDGPU debugfs setup calls `amdgpu_fw_attestation_debugfs_init()`. PSP firmware owns the record address and table contents. Userspace reads `amdgpu_fw_attestation` under the DRM primary debugfs root as binary records, not formatted text.

## Risks
The read path trusts PSP-provided VRAM address after basic offset conversion; incorrect addresses can produce invalid data or access failures. The ABI is binary and structure-layout-sensitive. The code returns `-EINVAL` for copy failures rather than `-EFAULT`. It logs the version at info level on first read, which may be noisy under repeated reads.

## Test and Build Signals
Build signals require debugfs and PSP support. Runtime signals include the debugfs file appearing only on supported dGPUs, successful binary reads of valid records, graceful EOF at invalid record or max table bounds, and warnings for invalid cookies or PSP address failures.
