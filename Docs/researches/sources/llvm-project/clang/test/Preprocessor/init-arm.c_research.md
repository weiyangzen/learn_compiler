# Research: sources/llvm-project/clang/test/Preprocessor/init-arm.c

Source group: `group-006024-e167001b2680`
Grouped report: `Docs/researches/groups/group-006024-e167001b2680_research.md`

## `sources/llvm-project/clang/test/Preprocessor/init-arm.c`
- Purpose: exhaustive regression test for 32-bit ARM/Thumb predefined macros across bare-metal, Windows/MSVC, Apple, BSD, EABI variants, hard/soft float, hardware divide, endianness, exception model, and Thumb mode.
- Important configuration:
  - Bare-metal `arm-none-none` and `armeb-none-none`.
  - Windows MSVC and MinGW exception handling checks.
  - EABI soft-float / soft-float-ABI / hard-float permutations.
  - NetBSD and Mach-O special cases.
  - `-mhwdiv`, `-mthumb`, and several `thumbv*` triples to validate `__THUMB_INTERWORK__` and `__thumb2__`.
- Important symbols/macros:
  - Core ARM identity/ABI: `__arm__`, `__APCS_32__`, `__ARMEL__`, `__ARMEB__`, `__ARM_EABI__`, `__ARM_PCS`, `__ARM_PCS_VFP`.
  - Float ABI behavior: `__SOFTFP__` is expected only for soft-float ABI without usable FPU; the `ARMEABISOFTFP_NOFP` vs `ARMEABISOFTFP_FP` blocks explicitly encode that distinction.
  - OS/toolchain specifics: `__ARM_DWARF_EH__` on NetBSD and Thumb MinGW DWARF EH, absence of `__ARM_EABI__` on Mach-O targets, `_M_ARM_NT` on Windows.
  - C++ surface: `__STDCPP_DEFAULT_NEW_ALIGNMENT__` varies by target family; Thumbv6m C++ checks `_GNU_SOURCE`.
  - Feature toggles: `__ARM_ARCH_EXT_IDIV__`, `__THUMB_INTERWORK__`, `__thumb2__`, `__ELF__`.
- Dependencies: lit `RUN:` commands via `clang_cc1` and full `clang`, matched with `FileCheck`.
- Integration role: acts as a contract for ARM target-selection, ABI lowering, and frontend macro emission that many system headers and runtime libraries depend on.
- Risks:
  - The float-ABI matrix is easy to break because `+soft-float`, `+soft-float-abi`, and presence/absence of FPU interact subtly.
  - Pointer-sized typedef macros differ by OS ABI (`int` vs `long`) and are regression-prone.
  - Thumb/ARM mode feature exposure is sensitive to triple parsing and command-line precedence.
- Study notes: the most valuable sections are the comparison pairs: little vs big endian, no-FPU vs FPU under `+soft-float-abi`, and Mach-O vs EABI. They show policy decisions, not just architecture facts.
