# Research: sources/linux/kernel/gcov/Makefile

## Purpose
This Makefile builds the kernel gcov support objects and injects source/object tree paths as compiler defines for coverage file generation.

## Important APIs/Data Structures
- `ccflags-y` defines `SRCTREE` and `OBJTREE` string macros for gcov code.
- `obj-y := base.o fs.o` always includes common gcov base and debugfs-facing code when this directory is built.
- `obj-$(CONFIG_CC_IS_GCC)` adds `gcc_base.o` and `gcc_4_7.o`.
- `obj-$(CONFIG_CC_IS_CLANG)` adds `clang.o`.
- Compiler-specific CFLAGS suppress missing prototype/declaration warnings for compiler ABI entry points.

## Control Flow
There is no runtime control flow in the Makefile. Kbuild selects the common objects plus either GCC or Clang implementation objects based on the compiler configuration.

## Dependencies
The file depends on kbuild object selection, `CONFIG_CC_IS_GCC`, `CONFIG_CC_IS_CLANG`, and gcov implementation files in the same directory. The `SRCTREE` and `OBJTREE` defines are consumed by gcov source code.

## Integration Points
- `base.o` provides list, event, and serialization helpers.
- `fs.o` is expected to expose coverage data through debugfs.
- GCC and Clang object files adapt compiler-emitted coverage data to the common gcov interfaces.

## Risks
- The compiler-specific objects expose symbols matching compiler instrumentation expectations; warning suppression avoids noise but can hide signature drift.
- Incorrect source/object tree defines can produce confusing coverage paths.

## Test/Build Signals
- Build signals include selecting the correct object set for GCC versus Clang and compiling without missing-symbol errors from compiler coverage constructors.
- Runtime signals include coverage output paths using the intended source and object tree prefixes.
