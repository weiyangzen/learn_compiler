# Research: sources/linux/arch/powerpc/kernel/vdso.c

## Purpose
This file owns PowerPC vDSO runtime setup inside the kernel: mapping the built vDSO image into user processes, wiring up the vvar/datapage mapping, fixing feature sections, and initializing per-architecture data exposed to user mode.

## Important APIs/Data Structures
- `vdso32_spec` and `vdso64_spec` are `struct vm_special_mapping` descriptors for the 32-bit and 64-bit images.
- `arch_setup_additional_pages()` and `__arch_setup_additional_pages()` install the vvar and text mappings into a new process.
- `vdso_fixup_features()` patches feature-dependent instruction sections in the prebuilt image.
- `vdso_setup_syscall_map()` fills `vdso_k_arch_data->syscall_map` and `compat_syscall_map`.
- `vdso_getcpu_init()` writes CPU/node data into `SPRG_VDSO`.
- `vdso_setup_pages()` builds page lists used by the special mappings.

## Control Flow
During init, `vdso_init()` populates cache-line metadata, fills syscall maps, performs fixups, and constructs page arrays for the embedded images. During exec, `arch_setup_additional_pages()` takes the mmap lock, chooses the 32-bit or 64-bit image, allocates aligned address space, installs the vvar mapping first, then the executable vDSO mapping, and records the resulting userspace pointer in `mm->context.vdso`. Mremap and close hooks keep that pointer coherent.

## Dependencies
- MM/VMA helpers such as `get_unmapped_area()`, `_install_special_mapping()`, and `vdso_install_vvar_mapping()`.
- Embedded image symbols from `vdso32_wrapper.S` and `vdso64_wrapper.S`.
- CPU/MMU/firmware feature fixup helpers and vDSO datapage structures.

## Integration Points
- Consumed by ELF binary loading through `arch_setup_additional_pages()`.
- Couples to the generated vDSO binaries, linker scripts, and assembly/C entry points under `arch/powerpc/kernel/vdso/`.
- Exposes syscall availability, cache geometry, timebase frequency, and getcpu data to user-mode fast paths.

## Risks
- Mapping layout and alignment are ABI-sensitive; user-space runtimes depend on stable behavior.
- Feature fixups must match the sections emitted by the linker scripts and assembly sources exactly.
- The vvar/vDSO split means accidental write/COW interactions on data pages can desynchronize user-visible time data, which the file documents explicitly.

## Test/Build Signals
- `arch_initcall(vdso_init)` and `early_initcall(vdso_getcpu_init)` are clear init-time hooks.
- Runtime validation comes from successful process startup plus correct `clock_gettime`, `gettimeofday`, `getcpu`, and cache flush behavior through the user-mode vDSO paths.
