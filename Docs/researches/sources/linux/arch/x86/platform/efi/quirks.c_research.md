# Research: sources/linux/arch/x86/platform/efi/quirks.c

## Purpose
This file holds x86-specific EFI quirks around variable-store safety, boot-services memory lifecycle, capsule-header special cases, config-table reuse across kexec, and failure handling for buggy runtime services. It exists to keep firmware defects from corrupting boot, shutdown, reboot, suspend, or runtime EFI behavior.

## Important APIs/Data Structures
- `efi_query_variable_store()` and `query_variable_store_nonblocking()` gate variable writes and optionally provoke firmware garbage collection through a dummy variable.
- `efi_arch_mem_reserve()`, `efi_reserve_boot_services()`, `efi_unmap_boot_services()`, and `efi_free_boot_services()` manage EFI boot-services memory descriptors and when they become reclaimable RAM.
- `struct quark_security_header` describes the Quark-specific signed capsule prefix parsed by `efi_capsule_setup_info()`.
- `struct efi_freeable_range` records deferred free ranges until normal page structures are ready.
- `efi_crash_gracefully_on_page_fault()` is a last-resort runtime-service fault handler that disables EFI runtime services after a firmware fault.

## Control Flow
- Early boot may set `efi_no_storage_paranoia` through `early_param`, which changes reserved-space policy for NVRAM writes.
- Variable writes first pass through store-size checks; if space is tight, the code may create and delete a dummy variable to trigger firmware GC before retrying.
- Boot-services regions are first reserved, then tagged if ownership is ambiguous, then later unmapped from EFI page tables and removed from the EFI memmap once virtual mode is established.
- Deferred boot-services freeing happens in `arch_initcall(efi_free_boot_services)` after ranges were collected by `efi_unmap_boot_services()`.
- Kexec reuse fixes selected configuration tables back to physical addresses, and Quark systems optionally strip a security header before generic capsule setup runs.

## Dependencies
- Uses global EFI state from `<linux/efi.h>` and `<asm/efi.h>`, including EFI memmap helpers and runtime-service dispatch.
- Depends on x86 memory-map helpers such as `e820__range_update()`, `kernel_unmap_pages_in_pgd()`, `real_mode_size_needed()`, and memblock reservation logic.
- Consults ACPI shutdown characteristics through `acpi_gbl_reduced_hardware` and `acpi_no_s5`.
- Quark capsule handling depends on CPU matching via `x86_match_cpu()`.

## Integration Points
- Exported helpers `efivar_reserved_space()` and `efi_query_variable_store()` are consumed by EFI variable code elsewhere in the kernel.
- Boot-services memory changes feed back into the global EFI memmap and the x86 E820 map seen by later boot stages.
- `efi_reboot_required()` and `efi_poweroff_required()` inform platform shutdown/reboot selection.
- `efi_capsule_setup_info()` plugs into generic capsule-update flow when `CONFIG_EFI_CAPSULE_QUIRK_QUARK_CSH` is enabled.

## Risks
- Incorrect boot-services ownership tagging can free memory still needed by firmware, drivers, crash kernels, or low-memory trampoline code.
- The dummy-variable GC workaround assumes firmware reacts predictably; on broken implementations it can still fail or misreport capacity.
- Runtime fault recovery intentionally disables EFI runtime services permanently, which avoids repeated crashes but can break later EFI-dependent features.
- The file mutates both EFI and E820 memory views; mismatches here are high-impact boot bugs.

## Test/Build Signals
- Built as part of x86 EFI platform support; no standalone test target is defined here.
- Presence of `arch_initcall()` and exported symbols indicates it is expected in real boot flows, not as a module.
- `CONFIG_EFI_CAPSULE_QUIRK_QUARK_CSH` controls the Quark capsule path.
- Logging strings around freeing boot-services memory, memmap install failures, and firmware page faults are the main runtime signals.
