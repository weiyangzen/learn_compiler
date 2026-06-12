# Research: sources/linux/arch/arm64/mm/mmap.c

## Purpose
This file defines ARM64 user-mapping protection policy. It validates physical address ranges for `/dev/mem` style access, maintains the architecture protection lookup table for VM flags, and converts `vm_flags_t` into final ARM64 page protections including BTI, MTE, GCS, EPAN, LPA2, and optional pkey state.

## Important APIs/Data Structures
- `protection_map[16]` is the core VM-flag-to-protection table.
- `gcs_page_prot` stores the special shadow-stack/GCS protection template.
- `valid_phys_addr_range()` and `valid_mmap_phys_addr_range()` validate `/dev/mem` access.
- `adjust_protection_map()` patches the table at boot based on CPU/system capabilities.
- `vm_get_page_prot()` is the exported architecture hook used by generic mmap/mprotect paths.

## Control Flow
- At boot, `adjust_protection_map()` runs via `arch_initcall()` and modifies the static table for EPAN execute-only support and LPA2 shared-bit behavior.
- Runtime protection lookup enters `vm_get_page_prot()`:
  1. special-case GCS shadow-stack VMAs,
  2. otherwise index the `protection_map`,
  3. add BTI `PTE_GP` if requested,
  4. switch memory type to tagged normal memory for MTE VMAs,
  5. attach permission-overlay bits for pkeys when available.
- `/dev/mem` reads and mmaps use the range-validation helpers to reject impossible or non-RAM-spanning ranges.

## Dependencies
- Generic MM, memblock, and IO headers.
- ARM64 capability queries such as `cpus_have_cap(ARM64_HAS_EPAN)`, `lpa2_is_enabled()`, `system_supports_gcs()`, and `system_supports_poe()`.
- Page-protection macros from `<asm/page.h>`.

## Integration Points
- `vm_get_page_prot()` is a core architecture callback used across user VMA creation and mprotect changes.
- MTE and BTI integration links userspace ABI flags to concrete PTE bits.
- Range validators support `/dev/mem` behavior without duplicating memblock knowledge elsewhere.

## Risks
- The static table is compact but easy to misuse; missing one VM flag interaction can produce incorrect user permissions.
- GCS and MTE are both special-case augmentations on top of the base table, so future flag combinations need careful ordering.
- LPA2 support clears `PTE_SHARED` from every entry at init time; architecture assumptions around shareability change materially here.

## Test/Build Signals
- `arch_initcall(adjust_protection_map)` is the boot-time configuration point.
- `EXPORT_SYMBOL(vm_get_page_prot)` exposes this logic to generic MM code and modules.
- Behavior is feature-gated by runtime capability checks rather than compile-time branching, so boot logs and feature probes matter when validating outputs.
