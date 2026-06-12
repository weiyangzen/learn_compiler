# Research: sources/linux/arch/mips/kernel/vdso.c

## Purpose
Initializes MIPS VDSO images and maps VDSO/VVAR/GIC user pages into new processes. It also chooses a randomized VDSO base that accounts for FPU delay-slot emulation pages.

## Important APIs/Data Structures
- `init_vdso_image()` populates `struct mips_vdso_image.mapping.pages` from the image's data backing.
- `init_vdso()` initializes the native image and optional o32/n32 images.
- `vdso_base()` computes the process mapping base.
- `arch_setup_additional_pages()` performs the actual mappings and stores `mm->context.vdso`.

## Control Flow
- `subsys_initcall(init_vdso)` prepares page arrays for all configured ABI VDSO images.
- `vdso_base()` starts from `STACK_TOP`, optionally skips a delay-slot emulation page, then randomizes and page-aligns the address when ASLR is enabled.
- `arch_setup_additional_pages()` locks the mm, optionally maps a delay-slot emulation page, sizes the total region including VVAR and optional GIC user page, finds an unmapped area, applies dcache alias coloring if needed, installs the VVAR mapping, optionally remaps the GIC user page, installs the VDSO image mapping, records the final VDSO address, and unlocks the mm.

## Dependencies
- Depends on generic VDSO/VVAR helpers, mmap helpers, randomization, per-ABI VDSO image symbols, MIPS GIC presence/base helpers, and cache-aliasing metadata such as `shm_align_mask`.

## Integration Points
- The active ABI chosen in the signal code points to one of the initialized `mips_vdso_image` instances.
- Signal delivery relies on VDSO trampoline offsets advertised through the ABI table.
- Process exec setup calls `arch_setup_additional_pages()` to install the mappings.

## Risks
- Cache alias coloring logic is crucial on aliasing dcache systems; incorrect coloring can expose stale VVAR time data to userspace.
- The optional GIC mapping is always created when hardware exists, even if not the current clocksource, so mapping correctness matters for future clocksource changes.
- Fixed-address delay-slot emulation mapping interacts directly with process virtual-address layout.

## Test/Build Signals
- `subsys_initcall(init_vdso)` is the initialization hook.
- `static_assert(VDSO_NR_PAGES == __VDSO_PAGES)` enforces image/page-count consistency at build time.
- Runtime signals include successful exec-time VDSO mapping and usable signal-return trampolines.
