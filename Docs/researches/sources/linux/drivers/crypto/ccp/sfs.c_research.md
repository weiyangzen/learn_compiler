# Research: sources/linux/drivers/crypto/ccp/sfs.c

## Purpose
Implements Seamless Firmware Servicing (SFS) userspace access through `/dev/sfs`. It manages a large firmware-visible command buffer, exposes firmware-version and update-package ioctls, and submits SFS commands through the PSP extended mailbox.

## Important APIs/Data Structures
- `sfs_dev_init()` allocates and prepares the SFS command buffer and registers the misc device.
- `sfs_ioctl()` handles `SFSIOCFWVERS` and `SFSIOCUPDATEPKG`.
- `send_sfs_get_fw_versions()` and `send_sfs_update_package()` build the two supported command classes.
- `struct sfs_command` and `struct sfs_device` from `sfs.h` define the shared extended-mailbox buffer and its backing HV_FIXED pages.

## Control Flow
- Init allocates a 2 MiB command buffer using `snp_alloc_hv_fixed_pages()`, marks it uncacheable with `set_memory_uc()`, stores it in `psp->sfs_data`, and registers a shared `/dev/sfs` misc device.
- `send_sfs_get_fw_versions()` pre-fills the firmware output page with `0xC7`, sets `payload_size` to two pages, and issues `PSP_SFS_GET_FW_VERSIONS`.
- `send_sfs_update_package()` validates the user-supplied payload name, loads `amd/<name>` from the firmware loader, aligns the package buffer to a 64 KiB boundary requirement, enforces the 2 MiB maximum, copies the blob into the command buffer, and issues `PSP_SFS_UPDATE`.
- The ioctl layer serializes access with `sfs_ioctl_mutex`, runs the command, and copies status plus output or extended status back to userspace even when firmware reports command-level errors via `-EIO`.

## Dependencies
- Depends on `sfs.h`, `sev-dev.h`, firmware loader APIs, and PSP extended mailbox support.
- Uses SNP HV_FIXED page helpers because firmware requires the command buffer in a stable page state.
- The command buffer caching mode depends on `linux/set_memory.h`.

## Integration Points
- Initialized from PSP core only when `psp->capability.sfs` is present.
- Exposes `/dev/sfs` as a single shared device even if multiple PSP-capable devices probe.
- Shares the SEV/SNP memory-ownership helpers but otherwise does not reuse SEV command submission.

## Risks
- The update path trusts a user-provided firmware filename after only NUL-termination validation; the path is constrained to the `amd/` firmware namespace but still couples userspace input to firmware-loader lookup.
- The large shared command buffer is globally serialized; any missing cleanup in failures could leave memory attributes wrong or HV_FIXED pages stranded.
- Firmware error reporting is split between mailbox status and an "extended status" word in the payload, so userspace must interpret both.

## Test/Build Signals
- `SFS_MAX_PAYLOAD_SIZE`, alignment logic, and `set_memory_uc()/set_memory_wb()` calls are strong signals that hardware-facing behavior matters more than unit-testability.
- Successful support is visible as `/dev/sfs` registration and a `"SFS support is available"` notice.
- Functional testing should include firmware-version query, oversized package rejection, missing firmware-file handling, and cleanup on init failure.
