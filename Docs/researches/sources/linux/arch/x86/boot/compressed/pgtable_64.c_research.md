# Research: sources/linux/arch/x86/boot/compressed/pgtable_64.c

## Purpose
Handles the compressed-kernel side of 5-level paging transitions on x86_64. It decides whether LA57 should be toggled, finds a low-memory trampoline slot, copies the trampoline code there, and preserves state needed by later extraction and debugging.

## Important APIs/Data Structures
- State variables `__pgtable_l5_enabled`, `pgdir_shift`, and `ptrs_per_p4d` publish the active paging geometry to later code.
- `find_trampoline_placement` scans boot params and low-memory conventions to reserve a 32-bit reachable trampoline window.
- `trampoline_32bit` stores the chosen trampoline address so later debug prints and restore logic can reference it.
- `configure_5level_paging` is the exported entry point that decides whether to switch paging mode and prepares the trampoline page table.

## Control Flow
The function sanitizes `boot_params`, checks for a `no5lvl` command-line override, and uses CPUID plus CR4 to determine whether the desired paging depth already matches hardware state. If a switch is needed, it finds a RAM slot below BIOS/EBDA limits, saves the original contents, zeroes the area, copies in `trampoline_32bit_src`, patches the long-jump immediate, and prepares either a synthetic top-level page table or a copied 4-level replacement. After the trampoline runs, it copies the new top-level page table out to the caller’s buffer, writes CR3, and restores the overwritten low-memory bytes.

## Dependencies
Depends on boot params, E820 data, string helpers, EFI signature checks, native CR/CPUID helpers, and the trampoline template exported from `startup/la57toggle.S`.

## Integration Points
Bridges the compressed-kernel decompressor with the later position-independent startup code by publishing the chosen paging mode and trampoline address. The exported globals are consumed by `map_kernel.c`, `misc.c`, and other early x86_64 boot code.

## Risks
This code writes executable trampoline bytes into low memory and temporarily clobbers the chosen slot, so a bad E820 map or BIOS assumption can corrupt unrelated state. The switch path also depends on 32-bit addressability and exact trampoline layout offsets.

## Test/Build Signals
Build signal is successful x86_64 compressed-boot linkage with the trampoline symbols resolved. Runtime signals are successful boot on systems where LA57 must change and correct reporting of the trampoline address in later debug output.
