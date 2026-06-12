# Research: sources/linux/arch/loongarch/Makefile

## Purpose
This file is the main LoongArch architecture Makefile. It defines default defconfigs, kernel image formats, compiler and assembler flags, relocation and addressing policies, installation targets, and other architecture-wide build rules.

## Important APIs/Data Structures
Key variables include `KBUILD_DEFCONFIG`, `KBUILD_DTBS`, `KBUILD_IMAGE`, `LDFLAGS_vmlinux`, and many `KBUILD_CFLAGS`/`KBUILD_AFLAGS` assignments such as `-mno-relax`, `-mthin-add-sub`, `-mla-global-with-pcrel`, `-fplt`, `-fno-jump-tables`, and `-mannotate-tablejump`. The `install:` target is the major explicit rule.

## Control Flow
Make conditionals select different default defconfigs and image names depending on configuration and firmware mode, then compose architecture-specific flags for built-in code versus modules. The resulting flag flow controls code generation for pointer access models, relocation style, patchable function entries, and table-jump annotation.

## Dependencies
It depends on generic Kbuild variables, compiler/assembler support for the selected flags, and configuration symbols inferred from `Kconfig`. The boot subtree and install script also depend on the image names and targets defined here.

## Integration Points
This file integrates with `boot/Makefile`, `boot/install.sh`, and header contracts such as `alternative.h` and `atomic.h`, whose semantics assume certain instruction-set features or relocation policies are enabled. It is the main bridge between Kconfig policy and actual compiler behavior for LoongArch.

## Risks
Compiler-flag mistakes here can build a kernel that assembles and links but uses an unsupported addressing or instruction model at runtime. Module-versus-builtin flag divergence is another risk because it changes relocation and symbol-access behavior across build modes.

## Test/Build Signals
The direct signal is successful full-architecture compilation and final link of the image target selected here. Additional signals come from building modules, DTBs, EFI images, and running the `install` target with the expected output names.
