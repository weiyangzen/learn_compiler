# Research: sources/llvm-project/clang/test/Driver/linux-as.c

Source group: `group-005811-928a22654cff`
Grouped report: `Docs/researches/groups/group-005811-928a22654cff_research.md`

## `sources/llvm-project/clang/test/Driver/linux-as.c`
Purpose: large matrix for how Linux targets pass endian, CPU, arch, FPU, float-ABI, PIC, and target-default assembler flags to external `as`. Important coverage spans ARM/Thumb/AArch64, PPC, SPARC, S390X, and PowerPC64 variants via `-no-integrated-as`; integration role is driver translation from frontend target options to GNU assembler CLI. Risk: target-default assumptions are encoded literally, so backend default changes will ripple here.
