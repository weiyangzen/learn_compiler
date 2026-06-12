# Research: sources/linux/arch/s390/kernel/vdso.c

## Purpose
- Maps the s390 vDSO and vvar pages into user processes, prepares the in-kernel copy of the shared object, and publishes helper sizes and boot-time getcpu initialization.

## Important APIs and Data Structures
- `vdso_mapping`: `vm_special_mapping` used for the executable vDSO text mapping, with `vdso_mremap()` updating `mm->context.vdso_base`.
- `vdso_getcpu_init()`: stores the current CPU number into the TOD programmable field; early initcall must run before SMP initialization.
- `arch_setup_additional_pages()`: architecture hook that maps vvar and vDSO pages into a new task.
- `vdso_setup_pages()` and `vdso_apply_alternatives()`: prepare the kernel-side page list and patch optional alternative instructions inside the embedded ELF image.

## Control Flow
- `vdso_init()` runs at arch init, patches the embedded `vdso.so`’s `.altinstructions` section, and builds `vdso_mapping.pages` from the incbin’d image.
- During exec, `arch_setup_additional_pages()` picks a randomized or fixed base, then `map_vdso()` allocates vvar first and installs the executable sealed special mapping after it.
- Successful mapping records `current->mm->context.vdso_base`; mremap of the special mapping also updates that base.

## Dependencies
- Embedded object boundaries `vdso_start[]`/`vdso_end[]` from `vdso_wrapper.S`, generic vvar mapping helpers, ELF section parsing, and alternative-instruction patching.
- Randomization and MM mapping helpers from the generic kernel.

## Integration Points
- User-space fast paths in the s390 vDSO depend on `context.vdso_base` and the data pages installed here.
- `stacktrace.c` uses `vdso_text_size()` to detect user stack frames inside the vDSO wrapper area.

## Risks
- The mapping layout is ABI-visible; wrong vvar/text placement or permissions would break glibc/vDSO fast paths.
- Alternative patching walks ELF internals inside the embedded image and must stay synchronized with the vDSO linker script and section names.

## Test/Build Signals
- Runtime signals include successful process exec with a mapped `[vdso]`, functioning vDSO time/getcpu/getrandom calls, and correct ASLR placement when randomization is enabled.
