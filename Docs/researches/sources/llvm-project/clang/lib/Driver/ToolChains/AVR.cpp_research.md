# Research: sources/llvm-project/clang/lib/Driver/ToolChains/AVR.cpp

Source group: `group-004900-01d92cf501c3`
Grouped report: `Docs/researches/groups/group-004900-01d92cf501c3_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/AVR.cpp`
- Purpose: AVR-specific toolchain and linker implementation, including MCU database, avr-libc discovery, include setup, target defaults, compiler-rt naming, and linker command construction.
- Important symbols/config:
  - The huge `MCUInfo` table is core data: MCU name -> subpath, family, and SRAM/data-region origin. Helpers `GetMCUSubPath`, `GetMCUFamilyName`, `GetMCUSectionAddressData` query it.
  - `AVRToolChain` initializes `GCCInstallation`, warns if `-mmcu` is missing, and only configures default search paths when GCC installation is valid and stdlib linking is enabled.
  - `AddClangSystemIncludeArgs` adds `avr-libc/include` when found.
  - `addClangTargetOptions` rejects C/C++ for `avr1`, defaults to `-fno-use-init-array` and `-fno-use-cxa-atexit`.
  - `AVR::Linker::ConstructJob` chooses `avr-ld` unless overridden, adds `--gc-sections`, library paths, device-specific avr-libc/libgcc paths, `__DATA_REGION_ORIGIN__`, LTO options, CRT object, `libgcc` or `compiler-rt`, `-lm -lc -l<cpu>`, optional linker script, `--relax`, and `-m<family>` emulation for `avr-ld`.
  - `getCompilerRT` hardcodes AVR static builtins naming under `<compiler-rt-path>/avr/libclang_rt.<component>.a`.
- Dependencies: `Generic_ELF`, GCC installation detection, common linker helpers, filesystem/path utilities, MCU mapping table maintained in-source.
- Integration role: concrete embedded target toolchain with nonstandard runtime discovery and strong dependence on avr-libc/GCC directory layout.
- Risks:
  - The MCU table is hand-maintained; unknown CPUs degrade into warnings and partial linking behavior.
  - Library/linker script discovery depends on avr-libc and GCC installation layouts.
  - Linking behavior diverges based on `libgcc` vs `compiler-rt`; only static runtime is supported.
  - `avr1` rejection is compile-time only; missing SRAM assumptions are encoded via diagnostics, not type-system constraints.
- Study notes: the MCU table is data, not just metadata; it materially drives link paths, emulation mode, and memory-region symbol definitions.
