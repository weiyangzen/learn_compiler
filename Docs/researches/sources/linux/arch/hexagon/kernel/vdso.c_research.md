# Research: sources/linux/arch/hexagon/kernel/vdso.c

## Purpose
This file installs the Hexagon VDSO support needed to expose a signal trampoline mapping in user space. Rather than implementing a broad VDSO API surface, it focuses on placing the trampoline code into a dedicated user-visible page.

## Important APIs/Data Structures
The primary routines are `vdso_init()`, `arch_setup_additional_pages(struct linux_binprm *bprm, int uses_interp)`, and `arch_vma_name(struct vm_area_struct *vma)`. The file manages the VDSO/trampoline page allocation and names the resulting VMA for visibility in process mappings.

## Control Flow
At boot, `vdso_init()` prepares the backing page containing the trampoline template. During `execve`, `arch_setup_additional_pages()` maps that page into the new process address space, and later VMA naming logic can identify it as a special region.

## Dependencies
It depends on MM and vmalloc interfaces, binary-format loading hooks, and the architecture ELF/VDSO declarations. The actual bytes installed come from `kernel/trampoline.S`, and signal code assumes the page is present.

## Integration Points
This file is the mapping side of the signal-return path shared with `signal.c` and `trampoline.S`. The exec loader calls `arch_setup_additional_pages()`, so the integration point is process creation rather than trap entry.

## Risks
If the trampoline page is missing, mapped at the wrong protection, or filled with the wrong bytes, user-space signal return breaks globally. VDSO mapping code is also security-sensitive because it creates executable user mappings supplied by the kernel.

## Test/Build Signals
The file is always built. Runtime validation includes successful process exec with the extra mapping, expected VMA naming, and working signal-handler return through the installed trampoline page.
