# Research: sources/llvm-project/clang/test/Preprocessor/init-ppc.c

Source group: `group-006025-df2e8bf0c7ca`
Grouped report: `Docs/researches/groups/group-006025-df2e8bf0c7ca_research.md`

## `sources/llvm-project/clang/test/Preprocessor/init-ppc.c`
- Purpose: regression coverage for 32-bit PowerPC predefined macros across generic bare-metal, CPU-specific `603e`, AIX versioning, Linux/OpenBSD, SPE/soft-float, and selected language-mode switches.
- Important symbols/configuration: checks architecture macros like `_ARCH_PPC`, `_ARCH_603`, `_ARCH_603E`, `_ARCH_PPCGR`; big-endian identity; type-model macros and widths; PPC-specific long-double behavior (`__LONGDOUBLE128`, `__LONG_DOUBLE_128__`) on generic/Linux targets; AIX-specific platform macros such as `_AIX*`, `_POWER`, `_IBMR2`, `__HOS_AIX__`, `__TOS_AIX__`; C++ `_WCHAR_T`; `_THREAD_SAFE` under `-pthread`; `__STDC_NO_ATOMICS__` and `__STDC_NO_THREADS__` for newer C modes on AIX; feature macros `__SPE__`, `__NO_FPRS__`, `__NO_LWSYNC__`, `__RSQRTE__`, `__RSQRTEF__`, `_SOFT_FLOAT`, `_SOFT_DOUBLE`.
- Dependencies: `%clang_cc1`, `FileCheck`, target triples for bare-metal/AIX/Linux/OpenBSD, and flags like `-fno-signed-char`, `-pthread`, `-mlong-double-64`, `-target-feature`.
- Integration role: guards PPC target macro contracts used by system headers and low-level runtime code, especially where AIX and Linux diverge.
- Risks: mixes many OS-specific ABI rules in one file, so platform changes can create noisy failures; AIX and Linux differ sharply in `long double`, `wchar_t`, and pointer-related typedef macros; negative checks around `_WCHAR_T` and `_THREAD_SAFE` are easy to overlook.
- Study notes: AIX is the main outlier here: 32-bit AIX keeps `_ARCH_PPC64`, uses 8-byte `long double`, and has 16-bit unsigned `wchar_t`; generic/Linux PPC keep 16-byte long double and 32-bit `wchar_t`.
