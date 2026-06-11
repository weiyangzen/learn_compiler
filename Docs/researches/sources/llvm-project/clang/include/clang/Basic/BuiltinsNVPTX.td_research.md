# Research: sources/llvm-project/clang/include/clang/Basic/BuiltinsNVPTX.td

Source group: `group-004785-621e512bd5de`
Grouped report: `Docs/researches/groups/group-004785-621e512bd5de_research.md`

## `sources/llvm-project/clang/include/clang/Basic/BuiltinsNVPTX.td`
This is a TableGen builtin specification for NVPTX/NVVM. It does more than list builtins: it builds feature-compatibility classes for SM versions and PTX versions, then attaches those to thousands of builtin definitions.

Important symbols/configuration:
- Includes `clang/Basic/BuiltinsBase.td`.
- Feature-model classes:
  - `SMFeatures`, `PTXFeatures`
  - `SMa<...>` for accelerated `a` GPUs
  - `SM_Base`, `SM_Instantiate` generate compatibility sets like `SM_90`, `SM_100a`, etc.
  - `PTX_InstantiateLoop` generates `PTX42` through `PTX92`.
- Builtin classes:
  - `NVPTXBuiltin`
  - `NVPTXBuiltinSM`
  - `NVPTXBuiltinPTX`
  - `NVPTXBuiltinSMAndPTX`
- Attribute blocks group common metadata such as `[NoThrow, Const]`, `[NoReturn]`, `[NoThrow]`.

Dependencies/integration role:
- This is a declarative frontend ABI surface for NVVM/PTX intrinsics.
- The generated SM/PTX feature strings control when builtins are visible.
- Builtins span special registers, math, atomics, warp vote/shuffle/match, barriers, async copy, mbarrier, address-space predicates, image builtins, and WMMA/MMA families.
- Uses Clang-specific prototype syntax including `_Vector`, `_ExtVector`, address-space-qualified pointers, `_Constant`, and varargs.

Risks:
- Feature construction is nontrivial; mistakes in the `SM_Base`/`SM_Instantiate` logic could misgate entire builtin families across GPU generations.
- This file mixes old always-available NVVM builtins with tightly versioned new features; regressions are likely to be target-availability issues rather than type issues.
- Many builtins differ only in suffixes like `ftz`, `sat`, `relu`, `oob`, `NaN`, `abs`; maintaining semantic consistency is hard.
- Address-space-qualified prototypes are ABI-sensitive and easy to mishandle.

Study notes:
- Start with the class hierarchy and generated feature symbols before reading builtin bodies.
- The file is organized by functional domain, not by instruction chronology.
- The SM/PTX gating is the key thing to understand; the builtin list itself is mostly systematic once the naming scheme is familiar.
