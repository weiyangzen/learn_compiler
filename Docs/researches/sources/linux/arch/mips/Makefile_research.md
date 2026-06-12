# Research: sources/linux/arch/mips/Makefile

## Purpose
This is the main architecture makefile for MIPS. It establishes toolchain conventions, ABI and endian flags, CPU-specific compiler options, architecture helper tools, output image names, and a large set of feature probes that gate optional MIPS instructions or workarounds.

## Important APIs/Data Structures
Key build variables include `tool-archpref`, `32bit-bfd`, `64bit-bfd`, `ld-emul`, `vmlinux-32`, `vmlinux-64`, `cflags-y`, and `all-*`.
The `archscripts` target builds MIPS-specific helpers such as `arch/mips/tools/elf-entry`, `loongson3-llsc-check`, and `arch/mips/boot/tools/relocs`.
The file also uses many compiler-probe helpers like `cc-option`, `as-option`, and `cc-option-yn`.

## Control Flow
The file first derives endianness and bitness-specific tool naming and linker emulation. It then picks default outputs (`vmlinux`, `vmlinux.32`, `vmlinux.64`, `vmlinuz`) based on Kconfig. After that it adds baseline kernel flags to disable PIC, enforce freestanding code, and shut off stack checks, then appends CPU-family and workaround-specific flags. Later sections probe toolchain support for SmartMIPS, microMIPS, MSA, virtualization, XPA, CRC, DSP, and GINV, exposing the results through preprocessor defines.

## Dependencies
It depends on many Kconfig symbols from `arch/mips/Kconfig`, plus the availability and behavior of GCC/Clang, binutils, and the `arch/mips/tools` helpers.

## Integration Points
Its flags must match the choices made in Kconfig. CPU family selections, ABI mode, relocatable-kernel support, and workaround symbols all feed directly into the compiler and assembler command lines. The generated tools are used again in the post-link phase.

## Risks
This file encodes architecture policy in fragile toolchain probes. A bad cross-prefix, stale CPU flag, or vendor binutils quirk can produce subtly wrong code. The explicit disabling of some assembler workarounds is intentional and can look unsafe unless the linked comments are understood.

## Test/Build Signals
The build products named in `all-*` reflect configuration immediately. Toolchain capability probes surface as extra preprocessor defines, and `archscripts` failures are an early indicator that the MIPS helper toolchain is not usable.
