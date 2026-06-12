# Research: sources/linux/arch/x86/Makefile

## Purpose
This is the main x86 architecture build script. It picks the default defconfig, sets architecture-wide C/Rust/assembler/linker flags, exports mitigation-related flag bundles, generates x86-specific headers and tools, and defines how the architecture produces `bzImage` and other boot artifacts.

## Important APIs/Data Structures
- Key exported flag bundles are `RETPOLINE_CFLAGS`, `RETHUNK_CFLAGS`, `RETPOLINE_RUSTFLAGS`, and `REALMODE_CFLAGS`.
- `BITS` and `UTS_MACHINE` are central derived variables that split the build into 32-bit and 64-bit forms.
- The generated-header rules for `cpufeaturemasks.h` and optional `orc_hash.h` are important build interfaces.
- Major targets are `all`, `bzImage`, `install`, `archscripts`, `archheaders`, and the legacy boot image targets.

## Control Flow
- The file starts by choosing a default defconfig based on host architecture when `ARCH=x86`.
- It next derives mitigation and stack-alignment flags, then sets common x86 compiler restrictions such as disabling SIMD usage in generic kernel code.
- A large architecture split configures 32-bit versus 64-bit code generation, stack alignment, tuning flags, and segment conventions.
- Later sections generate x86-specific helper artifacts, enumerate libraries/drivers, and define the `bzImage` build flow through `arch/x86/boot`.

## Dependencies
- The file depends heavily on Kconfig symbols like `CONFIG_X86_32`, `CONFIG_X86_64`, `CONFIG_X86_NATIVE_CPU`, `CONFIG_MITIGATION_RETPOLINE`, `CONFIG_UNWINDER_ORC`, and `CONFIG_X86_DECODER_SELFTEST`.
- It includes `arch/x86/Makefile_32.cpu` for 32-bit CPU tuning.
- Toolchain feature checks such as `cc-option`, `clang-min-version`, and `rustc-min-version` are used throughout.

## Integration Points
- `arch/x86/boot/Makefile` and `arch/x86/boot/compressed/Makefile` consume exported variables like `REALMODE_CFLAGS` and `BITS`.
- The cpufeature mask generation rule ties this file directly to `Kconfig.cpufeatures`.
- Post-build self-testing via `arch/x86/tools posttest` is enabled here when the decoder self-test symbol is selected.

## Risks
- The file mixes policy for C, Rust, assembler, linker, real-mode boot code, and mitigation hardening; changes can affect many subsystems simultaneously.
- Misconfigured mitigation flags can create subtle ABI or performance issues rather than immediate compile failures.
- The 32-bit and 64-bit paths share the file but diverge in important assumptions like code model, stack alignment, and red-zone handling.

## Test/Build Signals
- A clean `bzImage` build is the primary signal because this file orchestrates the top-level x86 image path.
- Generated files such as `cpufeaturemasks.h` and `orc_hash.h` are secondary build outputs that validate architecture preparation logic.
- Decoder self-test execution and successful creation of legacy image targets are additional signals for specialized configurations.
