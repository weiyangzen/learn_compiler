# Research: sources/llvm-project/clang/test/Preprocessor/init-ppc64.c

Source group: `group-006025-df2e8bf0c7ca`
Grouped report: `Docs/researches/groups/group-006025-df2e8bf0c7ca_research.md`

## `sources/llvm-project/clang/test/Preprocessor/init-ppc64.c`
- Purpose: broad PPC64/PPC64LE macro regression suite covering endianness, CPU generations, ELFv1/ELFv2 ABI selection, AIX/Linux target differences, and optional features like MMA, ROP protection, float128, rsqrt, and soft-float.
- Important symbols/configuration: validates `_ARCH_*` ladder from `630`/`pwr4` through `power11` and `future`; checks `_LP64`, `_CALL_ELF`, `_CALL_LINUX`, `_LITTLE_ENDIAN`, `__PPC64__`, `__powerpc64__`; feature macros `__MMA__`, `__PCREL__`, `__ROP_PROTECT__`, `__FLOAT128__`, `__RSQRTE__`, `__RSQRTEF__`, `_SOFT_FLOAT`, `_SOFT_DOUBLE`, `__NO_FPRS__`; verifies that `ppc64le` defaults align with ELFv2 and effectively power8-era macro sets.
- Dependencies: `%clang_cc1`, `FileCheck`, many target triples, `-target-cpu`, `-target-abi`, and `-target-feature`; C and C++ modes are both sampled.
- Integration role: protects ABI-visible frontend macro behavior for PowerPC64 system headers, libc/libstdc++, assembly stubs, and platform runtime code across Linux, FreeBSD/OpenBSD, and AIX.
- Risks: this is a dense compatibility matrix, so any default CPU/ABI policy change can invalidate many checks; AIX vs Linux type-model differences and ELFv1/v2 selection are especially sensitive; default `ppc64le` assumptions are encoded directly.
- Study notes: the useful anchors are `_CALL_ELF 1` vs `2`, Linux vs AIX `long double` behavior, and the monotonic `_ARCH_PWR*` accumulation per CPU generation; `future` intentionally inherits up through power11 plus `_ARCH_PWR_FUTURE`.
