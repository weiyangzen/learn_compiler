# Research: sources/llvm-project/clang/test/Sema/callingconv-ms_abi.c

Source group: `group-006051-906907c1e9a5`
Grouped report: `Docs/researches/groups/group-006051-906907c1e9a5_research.md`

## `sources/llvm-project/clang/test/Sema/callingconv-ms_abi.c`
Purpose: verify function pointer compatibility for `ms_abi` and `sysv_abi` on Win64/UEFI. `foo` with `ms_abi` can initialize a plain function pointer, but `bar` with `sysv_abi` cannot, and explicitly mismatched function-pointer types also fail. Integration role: ABI attributes participate in function type compatibility on these targets.
