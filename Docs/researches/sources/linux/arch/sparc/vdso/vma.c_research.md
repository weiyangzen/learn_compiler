# Research: sources/linux/arch/sparc/vdso/vma.c

## Purpose
Initializes the built-in SPARC vDSO images in kernel memory and maps the right native or compat image plus VVAR pages into new processes.

## Important APIs/Data Structures
- Key entry points: `init_vdso_image()`, `init_vdso()`, `arch_setup_additional_pages()`, and the boot parameter parser `vdso_setup()`.
- Important state: `vdso_enabled`, `vdso_mapping64`, `vdso_mapping32`, and `mm->context.vdso`.

## Control Flow
- During subsystem init, `init_vdso()` allocates pages for each built-in image and copies the linked vDSO contents into them.
- When a process is prepared, `arch_setup_additional_pages()` chooses the native or compat image, calls `map_vdso()`, randomizes the placement when ASLR is enabled, installs the text mapping, and then attaches the VVAR mapping.
- A `vdso=` boot parameter can disable the whole mechanism.

## Dependencies
- Depends on the generated `vdso_image_*_builtin` objects, generic VVAR mapping helpers, page allocation, ASLR helpers, and ELF or MM APIs.

## Integration Points
- This file is the runtime half of the SPARC vDSO stack, connecting the generated images to per-process address spaces.

## Risks
- Mapping order, page alignment, and compat-selection mistakes show up as userspace ABI failures rather than obvious kernel crashes.
- The init path must free partial allocations and disable vDSO cleanly on failure.

## Test/Build Signals
- Build signals include successful linkage against the generated image objects.
- Runtime signals are a populated `[vdso]` mapping, valid `mm->context.vdso`, and functioning fast-path time syscalls in user space.
