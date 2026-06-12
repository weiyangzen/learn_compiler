# Research: sources/linux/arch/x86/entry/vdso/common/Makefile.include

## Purpose
Supplies the shared Kbuild logic used by x86 `vdso32` and `vdso64` image builds. It strips unsuitable kernel flags, adds vDSO-specific compiler and linker options, runs the generic vDSO checker, and converts linked images into C blobs for the kernel.

## Important APIs/Data Structures
Important variables and rules include `vdsos-y`, `vobjs-y`, `flags-remove-y`, `flags-y`, `VDSO_LDFLAGS`, the `vdso` and `vdso_and_check` link commands, and the `VDSO2C` conversion step. It also defines how `.lds` files are preprocessed and how final `vdso*-image.o` objects are produced from linked `.so` files.

## Control Flow
The file first includes `lib/vdso/Makefile.include` for generic validation, then computes targets and per-object flags, strips kernel-only codegen options, adds PIC/unwind/cf-protection policy for user-visible images, links `vdso*.so.dbg`, strips selected sections into `vdso*.so`, and finally runs `vdso2c` to embed both binaries into generated C source.

## Dependencies
Depends on the generic `lib/vdso` make logic, architecture-local linker scripts, the host tool `arch/x86/tools/vdso2c`, and the `vobjs-y` provided by `vdso32/Makefile` or `vdso64/Makefile`. It also depends on compiler support for the chosen control-flow protection flags.

## Integration Points
This is the central build contract shared by both x86 vDSO ABIs. Its outputs are the embedded image objects that `vma.c` later maps into user processes, and its flags determine unwindability, ELF headers, exported sections, and mitigation-related code generation in the user-visible images.

## Risks
The build rules are high leverage: a bad flag change can make the vDSO non-PIC, non-debuggable, incompatible with user shadow stack or IBT expectations, or fail generic vDSO validation. The section-stripping step is also delicate because the runtime code expects `__ex_table` to be removed from the stripped user-facing image while metadata remains available in the debug image for embedding.

## Test/Build Signals
Build signals are successful creation of `vdso*.so.dbg`, `vdso*.so`, and `vdso*-image.o` plus passing the generic vDSO checker. Runtime signals are that mapped vDSOs work in user space, expose expected symbols, and preserve debugging/unwind behavior for consumers like libc and debuggers.
