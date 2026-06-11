# Research: sources/llvm-project/clang/test/Preprocessor/init-mips.c

Source group: `group-006025-df2e8bf0c7ca`
Grouped report: `Docs/researches/groups/group-006025-df2e8bf0c7ca_research.md`

## `sources/llvm-project/clang/test/Preprocessor/init-mips.c`
- Purpose: exhaustive Clang preprocessor regression test for MIPS target predefined macros across endianness, ABI, CPU revision, floating-point mode, and selected OS PIC conventions.
- Important symbols/configuration: checks `mips`/`mipsel`/`mips64` triples; o32 vs `-target-abi n32` vs n64 via `_ABIO32`, `_ABIN32`, `_ABI64`, `_MIPS_SIM`, `_LP64`, `_ILP32`; ISA/CPU macros such as `_MIPS_ARCH*`, `_MIPS_ISA*`, `__mips_isa_rev`; FP/config macros such as `__mips_fpr`, `_MIPS_FPSET`, `_MIPS_SPFPSET`, `__mips_hard_float`, `__mips_soft_float`, `__mips_single_float`, `__mips_nan2008`, `__mips_abs2008`; feature macros for `mips16`, `micromips`, DSP, MSA, `nomadd4`; OS-specific `__ABICALLS__` behavior for NetBSD/FreeBSD/OpenBSD.
- Dependencies: uses `%clang_cc1 -E -dM` and `FileCheck`; behavior is driven entirely by target triple, `-target-cpu`, `-target-abi`, `-target-feature`, relocation model, and language mode.
- Integration role: validates Clang `TargetInfo`/driver macro emission that libc headers, assembly conditionals, and ABI-sensitive source depend on.
- Risks: very brittle to intentional ABI/default changes; many literal numeric/type expectations mean small backend policy shifts cause wide diffs; error-path checks for invalid `fpxx` usage are easy to break when feature validation changes.
- Study notes: the file is most useful as a matrix reference: o32 defaults to 32-bit pointers and 8-byte `long double`, n32 keeps 32-bit pointers with 16-byte `long double`, n64 switches to LP64; `__mips_fpr` and `_MIPS_SPFPSET` encode subtle FP ABI state; R6 defaults also imply `__mips_nan2008`.
