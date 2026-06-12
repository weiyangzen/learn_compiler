# Research: sources/linux/arch/x86/kernel/cpu/microcode/amd.c

## Purpose
This file implements the AMD x86 microcode loader for both early boot and late runtime loading. It parses AMD container-formatted firmware, validates patch applicability and integrity, caches usable patches in memory, applies updates through AMD microcode MSRs, and integrates with the generic microcode core through a `microcode_ops` implementation.

## Important APIs/Data Structures
- `struct ucode_patch`: cached late-load patch entry with patch bytes, size, patch revision, and equivalent CPU identifier.
- `struct equiv_cpu_entry` and `struct equiv_cpu_table`: model the legacy AMD equivalence table used before Zen-family matching switched to encoded family/model/stepping patch IDs.
- `struct microcode_header_amd` / `struct microcode_amd`: on-disk and in-memory patch format.
- `struct cont_desc`: tracks the selected container and matching patch during early scanning.
- `verify_patch()`, `verify_container()`, `verify_equivalence_table()`: firmware/container validation helpers.
- `load_ucode_amd_bsp()`, `load_ucode_amd_ap()`, `reload_ucode_amd()`: early boot and resume/application entry points used by the generic core.
- `request_microcode_amd()`, `apply_microcode_amd()`, `collect_cpu_info_amd()`: late-loading callbacks exported via `microcode_amd_ops`.
- `__apply_microcode_amd()`: the low-level patch writer using `MSR_AMD64_PATCH_LOADER`.

## Control Flow
Early boot starts in `load_ucode_amd_bsp()`: it records the BSP CPUID signature and current patch level, optionally disables SHA checking via a boot parameter, finds built-in or initrd blobs, scans glued-together containers with `scan_containers()`, selects the matching patch, and applies it in place before the initrd disappears. A follow-on early initcall, `save_microcode_in_initrd()`, reparses the chosen container once normal allocation is available and builds the persistent cache/equivalence-table state for APs and resume.

Late loading starts when the generic core calls `request_microcode_amd()`. That routine picks the family-specific firmware filename, validates the container, then `load_microcode_amd()` rebuilds the cached patch set and reports whether a newer patch exists for any node-local representative CPU. When the generic core stops/rendezvouses CPUs, `apply_microcode_amd()` looks up the cached patch for the current CPU, skips already-newer revisions, writes the patch through the loader MSR, verifies the new revision, and updates `cpu_data()` and `boot_cpu_data` state.

## Dependencies
- Depends on `internal.h` for the generic microcode interface, early-load helpers, debug state, and `ucode_cpu_info`.
- Includes `amd_shas.c` for the static SHA-256 digest allowlist.
- Uses firmware/initrd helpers (`firmware_request_builtin()`, `request_firmware_direct()`, `find_microcode_in_initrd()`), list management, vmalloc, and crypto SHA-256 routines.
- Uses x86 CPU/MSR helpers such as `native_cpuid_eax()`, `native_rdmsr()`, `native_wrmsrq()`, `invlpg()`, and topology/node iteration helpers.

## Integration Points
- Supplies `microcode_amd_ops` to `core.c`, binding AMD-specific request/apply/finalize logic into the shared sysfs, CPU hotplug, and late-load orchestration path.
- Consumes `early_data`, `hypervisor_present`, `microcode_rev[]`, and `force_minrev` from the generic microcode layer.
- Reads firmware from built-in blobs or initrd paths documented by the microcode subsystem: `kernel/x86/microcode/AuthenticAMD.bin` and `amd-ucode/microcode_amd*.bin`.
- Updates per-CPU revision reporting that `core.c` later exposes in sysfs.

## Risks
- Validation is format-heavy and easy to regress: wrong section sizing, mixed-family containers, or bad equivalence-table handling can silently skip valid patches or reject whole containers.
- Zen-vs-pre-Zen matching logic differs substantially; a bug in `patch_cpus_equivalent()` or `patch_newer()` could pick an incorrect patch lineage.
- Disabling SHA checking via `microcode.amd_sha_check=off` deliberately taints the kernel and weakens protection against malformed or malicious firmware.
- Late loading is disabled when `force_minrev` is set, so behavior diverges from Intel and from early-load paths.
- Cache replacement and cleanup must stay consistent or stale patch blobs/equivalence tables can survive failed reload attempts.

## Test/Build Signals
- Build signal: this file is the AMD implementation behind `CONFIG_CPU_SUP_AMD` and exports `init_amd_microcode()` / `exit_amd_microcode()` for the generic core.
- Runtime signals: `pr_info`/`pr_err` logs cover SHA failures, unsupported chipset-specific patches, revision changes, and firmware load errors.
- Sanity checks: successful apply requires the post-write patch level to equal `mc->hdr.patch_id`; failure returns `UCODE_ERROR`.
- Early initcall coverage comes from `save_microcode_in_initrd()`, which exercises container parsing even when no late load happens.
