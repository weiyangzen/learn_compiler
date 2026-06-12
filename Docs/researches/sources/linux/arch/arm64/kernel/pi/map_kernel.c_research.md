# Research: sources/linux/arch/arm64/kernel/pi/map_kernel.c

## Purpose
Builds the initial runtime kernel virtual mapping in position-independent early boot, including KASLR placement, optional relocation, optional dynamic SCS patching, FDT mapping, LPA2 idmap remapping, and final TTBR handoff.

## Important APIs/Data Structures
Important functions are `map_segment()`, `unmap_segment()`, `map_kernel()`, `set_ttbr0_for_lpa2()`, `remap_idmap_for_lpa2()`, `map_fdt()`, `ng_mappings_allowed()`, and the exported entry `early_map_kernel()`. The code uses PI globals such as `init_pg_dir`, `swapper_pg_dir`, and override helpers from `pi.h`.

## Control Flow
`early_map_kernel()` maps the FDT, clears BSS and initial page tables, parses feature overrides, derives VA bit constraints and KASLR offset, decides whether non-global mappings are allowed, and then calls `map_kernel()`. `map_kernel()` builds temporary RW mappings for text when relocation or dynamic SCS patching is needed, switches TTBR1 to those temporary tables, performs relocation and optional `scs_patch()`, unmaps and remaps executable text with final permissions/BTI guarding, copies the root PGD to `swapper_pg_dir`, and switches TTBR1 again to the final tables. LPA2-capable boots may first rebuild the idmap through `remap_idmap_for_lpa2()` so descriptor bits are interpreted safely once `TCR.DS` is enabled.

## Dependencies
Depends on page-table primitives from `map_range.c`, cache/TLB helpers, libfdt, CPU feature tests, relocation/SCS patch helpers, feature override state, and many linker-exported kernel segment boundaries.

## Integration Points
This is the heart of the arm64 PI startup library that `head.S` calls after enabling a minimal MMU environment. It connects KASLR, relocation, PAC/SCS/BTI policy, early feature overrides, and the final kernel page-table handoff.

## Risks
The code performs live page-table replacement extremely early, so permission changes, contiguous-descriptor remaps, and LPA2 transitions must avoid TLB conflicts. It also conditionally rewrites text for relocation and SCS, so cache maintenance and executable remapping must be exact.

## Test/Build Signals
Build signals are the numerous `CONFIG_*` branches for relocatable, randomize-base, BTI, PAC, LPA2, and dynamic SCS support. Runtime diagnostics are minimal here; success is mostly “the kernel continues booting.”
