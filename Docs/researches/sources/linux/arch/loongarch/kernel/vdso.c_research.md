# Research: sources/linux/arch/loongarch/kernel/vdso.c

## Purpose
This file sets up the LoongArch vDSO image and maps it into user processes together with the VVAR data area. It also records the mapped vDSO base in `mm->context.vdso`.

## Important APIs/Data Structures
The main objects are the global `struct loongarch_vdso_info vdso_info`, `init_vdso()`, `vdso_base()`, and `arch_setup_additional_pages()`. The code prepares `code_mapping.pages` from the built-in `vdso_start`/`vdso_end` image and delegates VVAR handling to `vdso_install_vvar_mapping()`.

## Control Flow
`init_vdso()` runs at `subsys_initcall` time, verifies page alignment, initializes per-CPU VDSO architecture data, allocates the page-pointer array, and resolves the backing PFNs. During exec setup, `arch_setup_additional_pages()` chooses a randomized base, reserves VVAR plus code space, installs the VVAR mapping first, then installs the executable special mapping for the vDSO text and stores the final address in the mm context.

## Dependencies
The file depends on generic ELF/binfmt/mm helpers, the vDSO datastore/VVAR helpers, generated `vdso-offsets.h`, and LoongArch-specific vDSO definitions from `<asm/vdso.h>` and `<asm/vdso/vdso.h>`. It also uses stack-top randomization constants defined by the vDSO headers.

## Integration Points
The exec path calls `arch_setup_additional_pages()`, user-space signal trampolines use `offset_sigreturn`, and `vdso_mremap()` keeps `mm->context.vdso` current across remaps. The VVAR/vDSO split is the architecture contract shared with user-space libc.

## Risks
Mapping order matters: VVAR must precede the executable image at the computed base. A stale or incorrect `vdso_info.code_mapping.pages` array would break every process mapping, and incorrect randomization bounds could collide with the process layout.

## Test/Build Signals
Build-time signals include generation of `vdso-offsets.h` and successful linkage of the embedded vDSO image. Runtime signals are successful `arch_setup_additional_pages()` during exec and correct user-space access to vDSO time/signal helpers.
