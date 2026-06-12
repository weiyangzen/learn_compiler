# Research: sources/linux/arch/arm64/mm/ioremap.c

## Purpose
This file provides ARM64-specific `ioremap` behavior. It blocks accidental RAM remaps, allows optional architecture hooks to alter protection attributes, exposes the normal `__ioremap_prot()` entry point, and initializes early ioremap support.

## Important APIs/Data Structures
- `arm64_ioremap_prot_hook_register()` registers a single `ioremap_prot_hook_t`.
- `__ioremap_prot()` validates the target physical range and delegates to `generic_ioremap_prot()`.
- `early_ioremap_init()` initializes early fixmap-backed ioremap handling.
- `arch_memremap_can_ram_remap()` tells memremap code whether a RAM range may be remapped.
- State is minimal: one static function pointer `ioremap_prot_hook`.

## Control Flow
- A subsystem may register one protection-adjustment hook early; duplicate registration is rejected with `-EBUSY`.
- Normal mapping requests enter `__ioremap_prot()`, which:
  1. rejects addresses outside `PHYS_MASK`,
  2. warns and rejects if the PFN belongs to normal mapped RAM,
  3. invokes the optional protection hook,
  4. falls back to `generic_ioremap_prot()`.
- Early boot uses `early_ioremap_init()` after fixmaps are ready.

## Dependencies
- Generic MM and IO support from `<linux/mm.h>` and `<linux/io.h>`.
- `pfn_is_map_memory()` from ARM64 init code to distinguish RAM from device memory.
- Optional confidential-computing style consumers that want to rewrite page protections.

## Integration Points
- Exported `__ioremap_prot` is the architecture backend for kernel IO mappings.
- The hook registration path is the extension point for special environments such as protected or encrypted memory mappings.
- `arch_memremap_can_ram_remap()` feeds generic `memremap` policy for RAM-capable remaps.

## Risks
- The hook is single-registration global state, so initialization order matters.
- Rejecting RAM mappings is a safety feature, but code that assumes it can ioremap DRAM will fail here.
- The physical-range overflow check uses `last_addr`; callers with size wraparound bugs are cut off early rather than partially mapped.

## Test/Build Signals
- `EXPORT_SYMBOL(__ioremap_prot)` shows this file backs external callers.
- `WARN_ON` and `WARN_ONCE` are the main runtime diagnostics for double hook registration and RAM remap attempts.
- There are no initcalls here beyond the explicit `early_ioremap_init()` hook, so successful integration is usually visible through boot-time users rather than standalone tests.
