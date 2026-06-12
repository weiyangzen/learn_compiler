# Research: sources/linux/arch/x86/entry/vdso/Makefile

## Purpose
Selects the kernel-side x86 vDSO support objects and subdirectories that should be built for the current configuration.

## Important APIs/Data Structures
The file adds regular objects `vma.o` and `extable.o`, optionally `vdso32-setup.o`, and conditionally descends into the `vdso64/` and `vdso32/` subdirectories. Its “API” is purely Kbuild object selection driven by `CONFIG_X86_64` and `CONFIG_COMPAT_32`.

## Control Flow
Make expands the `obj-*` lines and either includes or skips the corresponding objects and subdirectories. There is no custom rule logic here; it is a small declaration layer above the deeper vDSO build files.

## Dependencies
Depends on Kbuild and on the subordinate Makefiles under `vdso/common`, `vdso32`, and `vdso64`. The chosen objects are consumed by the architecture build and later by process setup code that maps the finished images.

## Integration Points
This is the top-level build switch for the x86 vDSO subsystem. It ties the runtime mapping code in `vma.c` and exception-fixup code in `extable.c` to the actual image-producing subdirectories.

## Risks
Misconfigured object selection here can silently omit an entire ABI’s vDSO support or build support code without the corresponding image directory. Because the file is small, mistakes usually manifest as missing symbols or absent runtime mappings rather than subtle logic bugs.

## Test/Build Signals
Signals are whether `vma.o`, `extable.o`, `vdso32-setup.o`, `vdso32/`, and `vdso64/` appear in the build under the expected configs. Runtime confirmation comes from successful additional-page setup for 32-bit or 64-bit processes.
