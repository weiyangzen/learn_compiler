# Research: sources/llvm-project/clang/test/Driver/ppc-abi.c

Source group: `group-005815-daf40665f553`
Grouped report: `Docs/researches/groups/group-005815-daf40665f553_research.md`

## `sources/llvm-project/clang/test/Driver/ppc-abi.c`
PowerPC ABI selection coverage for ELFv1/ELFv2 across endianness and OSes, plus interaction with PIC and long-double sub-ABIs. Important checks are `-target-abi`, FreeBSD/OpenBSD/musl defaults, `-mabi=elfv1|elfv2|altivec|ieeelongdouble|ibmlongdouble`, and preservation of `-mabi=ieeelongdouble` without changing `-target-abi`; integration role is to pin driver ABI inference before backend codegen. Risk is target-policy churn, especially around default ELFv2 transitions and long-double handling.
