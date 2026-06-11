# Research: sources/llvm-project/clang/test/CodeGen/ms_abi_aarch64.c

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/ms_abi_aarch64.c`
Purpose: AArch64 coverage for `ms_abi`. It checks win64cc calls on non-Windows, `__builtin_ms_va_*` handling, vararg struct fetches, and HFA passing/vararg behavior in `msabi_hfa`, `msabi_hfa_vararg`, `call_msabi_hfa*`, and `get_msabi_hfa_vararg`. Risk is especially high around HFA vararg flattening and 8/16-byte va_arg strides.
