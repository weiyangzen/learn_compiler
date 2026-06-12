# Research: sources/linux/arch/x86/Makefile.um

## Purpose
This is the x86 User-Mode Linux architecture Makefile. It configures how UML-on-x86 is compiled and linked, with separate handling for 32-bit and 64-bit builds and additional restrictions intended to match kernel expectations rather than a normal user-space binary.

## Important APIs/Data Structures
- `core-y += arch/x86/crypto/` extends the UML architecture core object list.
- Architecture selectors such as `START`, `ELF_ARCH`, `ELF_FORMAT`, and `LDS_EXTRA` define the UML link model.
- `KBUILD_CFLAGS`, `KBUILD_AFLAGS`, `KBUILD_LDFLAGS`, `KBUILD_RUSTFLAGS`, and `LINK-y` are the main build interfaces adjusted here.

## Control Flow
- The file first disables SIMD/FPU-style target features where the toolchain combination supports it.
- It then splits on `CONFIG_X86_32`.
- The 32-bit branch sets ELF/i386 link parameters, imports `Makefile_32.cpu`, relaxes stack alignment, and adds freestanding semantics.
- The 64-bit branch sets x86-64 ELF metadata, 64-bit flags, and an optional runtime library search path.

## Dependencies
- The file depends on `CONFIG_X86_32`, `CONFIG_CC_IS_CLANG`, `gcc-min-version`, and `CONFIG_LD_SCRIPT_DYN_RPATH`.
- It includes `arch/x86/Makefile_32.cpu` for 32-bit tuning behavior.

## Integration Points
- UML’s x86 build inherits the common Kbuild environment and consumes the same generated target description used for Rust.
- The chosen ELF metadata and linker flags feed UML-specific link scripts and final executable layout.
- `vdso-install-y` on the 64-bit side ties this file into UML’s vDSO packaging path.

## Risks
- This file intentionally diverges from the normal kernel `arch/x86/Makefile`; copying settings blindly between them would be risky.
- The toolchain-compatibility condition around disabling SSE/MMX is easy to get wrong and can break older GCC builds.
- 32-bit UML still depends on CPU-tuning imports, so config changes there can propagate into user-mode builds unexpectedly.

## Test/Build Signals
- Successful UML builds for both `CONFIG_X86_32` and `CONFIG_X86_64` are the direct validation signal.
- The final ELF class, link address, and vDSO install artifacts provide observable outputs showing the branch logic worked as intended.
