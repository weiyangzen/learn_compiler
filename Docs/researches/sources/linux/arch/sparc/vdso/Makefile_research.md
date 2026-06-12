# Research: sources/linux/arch/sparc/vdso/Makefile

## Purpose
Describes how SPARC builds its 64-bit and compat 32-bit vDSO shared objects, converts them into kernel-built-in images, and links the runtime mapping support.

## Important APIs/Data Structures
- Build products include `vdso-image-64.o`, `vdso-image-32.o`, `vma.o`, the host tool `vdso2c`, and linked objects like `vdso-note.o` and `vclock_gettime.o`.
- Important build variables include `vobjs-y`, `VDSO_LDFLAGS_*`, `CFL`, `KBUILD_CFLAGS_32`, and the `quiet_cmd_vdso` rules.

## Control Flow
- The file first includes the generic vDSO validation makefile, then defines how to link `.so.dbg` images, strip them into `.so`, and convert them into generated C sources with `vdso2c`.
- It sets separate 64-bit and compat 32-bit compile or link flags, including fixed-register exclusions and userspace-safe code-generation flags.
- Finally it wires the generated images into the kernel object graph.

## Dependencies
- Depends on generic `lib/vdso/Makefile.include`, the host build toolchain, and architecture-specific compiler or linker flags for both SPARC ABIs.

## Integration Points
- This is the build-system glue connecting the source-side vDSO implementation, linker scripts, note sections, image-conversion host tool, and the runtime mapping code in `vma.c`.

## Risks
- vDSO build flags are unusually sensitive: wrong PIC, register, or relocation settings can produce a valid build artifact that fails only at runtime in user space.
- The compat path also depends on carefully scrubbed 64-bit flags so the 32-bit image is not contaminated by kernel defaults.

## Test/Build Signals
- Strong build signals are successful `vdso` and `vdso2c` rules plus the generic vDSO checker passing.
- Runtime signals are correct exported symbols and successful mapping of both 64-bit and compat images.
