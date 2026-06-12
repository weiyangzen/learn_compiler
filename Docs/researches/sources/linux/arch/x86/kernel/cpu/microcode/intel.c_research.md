# Research: sources/linux/arch/x86/kernel/cpu/microcode/intel.c

## Purpose
This file implements the Intel x86 microcode backend. It validates Intel microcode blobs, locates the best revision for the current CPU signature/platform ID, supports early loading and resume reload, stages firmware into hardware mailbox interfaces when available, enforces late-load safety rules such as minimum revision requirements and blacklist checks, and plugs into the generic microcode core.

## Important APIs/Data Structures
- `struct extended_signature` / `struct extended_sigtable`: represent Intel extended signature tables appended to blobs.
- `struct staging_state`: tracks mailbox-based microcode staging progress.
- `intel_collect_cpu_info()`, `intel_find_matching_signature()`, `intel_microcode_sanity_check()`: exported helpers for identifying and validating Intel payloads.
- `scan_microcode()`, `get_microcode_blob()`, `parse_microcode_blobs()`: blob selection/parsing helpers.
- `stage_microcode()`, `do_stage()`, `send_data_chunk()`, `fetch_next_offset()`: hardware staging path for systems advertising MCU staging.
- `load_ucode_intel_bsp()`, `load_ucode_intel_ap()`, `reload_ucode_intel()`: early/resume application entry points.
- `request_microcode_fw()`, `apply_microcode_late()`, `finalize_late_load()`: generic-core callbacks published via `microcode_intel_ops`.

## Control Flow
Early boot collects CPU signature data with `intel_collect_cpu_info()`, finds either a built-in firmware object or the initrd blob, scans for the newest matching revision, and applies it through `MSR_IA32_UCODE_WRITE`. If the BSP loaded a patch successfully, `save_builtin_microcode()` later reopens the same firmware and persists the chosen blob in kernel memory for APs and resume.

Late loading begins in `request_microcode_fw()`, which builds a family-model-stepping filename, rejects known-bad Broadwell X cases via `is_blacklisted()`, and passes the firmware bytes to `parse_microcode_blobs()`. That parser validates every candidate with checksum and signature checks, skips older revisions, enforces `min_req_ver` policy, and stores the newest suitable blob in `ucode_patch_late`. During the stop-machine phase driven by `core.c`, `apply_microcode_late()` writes the patch, rereads the hardware revision, and updates BSP/AP revision bookkeeping.

## Dependencies
- Depends on `internal.h` for generic microcode integration.
- Uses x86 MSR/CPUID helpers, firmware APIs, initrd helpers, I/O remapping, and VM allocation helpers.
- Uses architectural capability MSRs to detect the optional staging mailbox feature.
- Shares CPU signature structures with the generic microcode code path.

## Integration Points
- Supplies `microcode_intel_ops` to `core.c`, including optional `.stage_microcode` and `.use_nmi` behavior for the late-load path.
- Consumes `find_microcode_in_initrd()` and `microcode_loader_disabled()` from the generic layer.
- Exposes three exported helpers (`intel_collect_cpu_info`, `intel_find_matching_signature`, `intel_microcode_sanity_check`) for other kernel Intel-microcode-aware code.
- Firmware naming integrates with the standard `intel-ucode/%02x-%02x-%02x` layout plus the shared early path `kernel/x86/microcode/GenuineIntel.bin`.

## Risks
- Intel blob parsing has multiple checksum domains; a mistake in header-size or extended-table logic can accept corrupted firmware or reject valid firmware.
- The staging mailbox path introduces a second hardware protocol with MMIO ordering, retry, timeout, and package-uniqueness assumptions.
- `min_req_ver` enforcement changes safety semantics during late loading; `force_minrev` and blacklist checks make behavior highly policy-sensitive.
- `ucode_patch_va` / `ucode_patch_late` ownership is subtle and tied to early initcalls plus late-load finalize paths.

## Test/Build Signals
- Build signal: `init_intel_microcode()` rejects unsupported families and enables staging only when enumeration MSRs advertise it.
- Runtime signals: sanity-check errors, unsafe-update logs, blacklist warnings, staging success/failure logs, and revision changes are explicit.
- Verification signal: `__apply_microcode()` only reports success when the reread microcode revision exactly matches the blob revision.
- Early initcall `save_builtin_microcode()` and exported helpers provide additional exercised paths beyond sysfs-triggered late loading.
