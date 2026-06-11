# Research: sources/llvm-project/clang/lib/Headers/velintrin_gen.h

Source group: `group-004942-63a052cfac33`
Grouped report: `Docs/researches/groups/group-004942-63a052cfac33_research.md`

## `sources/llvm-project/clang/lib/Headers/velintrin_gen.h`
- Purpose: generated name-mapping header that binds the public `_vel_*` API surface to `__builtin_ve_vl_*` compiler builtins.
- Important symbols/configuration: the visible file is almost entirely `#define _vel_name __builtin_ve_vl_builtin_name`; naming encodes operand shapes and masking, for example `vvvl`, `vsvl`, `vvmvl`, and separate prefixes for packed/vector-mask/float/integer forms.
- Dependencies: depends on Clang recognizing VE builtins; included by `velintrin.h`, and indirectly consumed by `velintrin_approx.h`.
- Integration role: this is the ABI/compiler boundary for VE intrinsics. Frontend headers expose C/C++ spellings while codegen keys off the builtin names.
- Risks/study notes: because this is macro-only, there is no extra semantic checking or documentation in the header; understanding the suffix convention is essential for maintenance, and any builtin/header drift would break the public intrinsic surface broadly.
