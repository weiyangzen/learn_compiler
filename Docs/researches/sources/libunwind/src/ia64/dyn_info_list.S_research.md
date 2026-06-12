# Research: sources/libunwind/src/ia64/dyn_info_list.S

## Purpose
- This assembly file emits a special IA-64 unwind-table entry that lets libunwind locate the dynamic unwind-registration list at runtime.
- It acts as a small metadata beacon rather than executable code.

## Important APIs/Data Structures
- The exported hidden symbol is `_U_dyn_info_list`.
- The file defines one `.IA_64.unwind_info` record with the cookie string `dyn-list` and one `.IA_64.unwind` table entry whose start and end offsets are both zero.

## Control Flow
- There is no runtime control flow. The file only emits sections and data records that unwind-table scanners can recognize later.
- The zero-length table entry is intentionally placed first so lookup code can identify it quickly as the dynamic-registration locator rather than as a real procedure range.

## Dependencies
- The file depends on IA-64 unwind section conventions, gp-relative relocation support, and the `_U_dyn_info_list` symbol contract expected by libunwind's dynamic-info lookup code.
- It is excluded in `UNW_REMOTE_ONLY` builds because the local dynamic-registration list has no meaning there.

## Integration Points
- The dynamic-info lookup in `Gtables.c` scans for this specially shaped entry and recovers the GP-relative pointer to the registration list from the emitted data.
- Because it lives in the unwind sections, it integrates with the same module-discovery machinery as ordinary unwind tables without needing a separate exported function.

## Risks
- The format is intentionally special-case and fragile: if the cookie string, zero-length range, or gp-relative pointer layout changes, discovery code will stop finding the dynamic list.
- Since the file contains only metadata, breakage may not show up until a process relies on dynamically registered unwind info rather than only static tables.

## Test/Build Signals
- The main build signal is successful assembly into the IA-64 unwind sections with no executable stack requirement.
- A runtime signal is that dynamic unwind registration can be located through the synthetic first unwind-table entry.
