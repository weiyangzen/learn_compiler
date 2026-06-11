# Research: sources/llvm-project/clang/test/CodeGen/ms-mixed-ptr-sizes.c

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/ms-mixed-ptr-sizes.c`
Purpose: tests Windows mixed pointer-size qualifiers. `__ptr32`, `__ptr64`, `__sptr`, and `__uptr` must map to distinct address spaces and cast/compare correctly across x86/x64/AArch64 in `test_sign_ext`, `test_zero_ext`, `test_trunc`, `test_noop`, `test_other`, and `test_compare*`. Integration role is pointer-type lowering; risk is silent sign/zero-extension errors or comparisons in the wrong address space.
