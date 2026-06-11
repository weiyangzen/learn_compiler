# Research: sources/llvm-project/clang/test/Driver/csky-mfpu.c

Source group: `group-005807-45a488f6b128`
Grouped report: `Docs/researches/groups/group-005807-45a488f6b128_research.md`

## `sources/llvm-project/clang/test/Driver/csky-mfpu.c`
- Purpose: tests CSKY `-mfpu` and float ABI lowering into target features.
- Important config: values like `fpv2`, `fpv2_divd`, `fpv3`, `fpv3_hf`, `fpv3_hsf`, `fpv3_sdf`, `auto`, plus `-mhard-float`; checks `+hard-float`, `+hard-float-abi`, and specific FPU feature bits.
- Integration role: CSKY floating-point configuration bridge between driver options and backend feature toggles.
- Risks/study notes: good reference that `softfp`/ABI choices affect both feature enablement and runtime expectations; also shows `-mcpu` can constrain which FPU family is expected.
