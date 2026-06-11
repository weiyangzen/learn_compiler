# Research: sources/llvm-project/clang/lib/Headers/hlsl.h

Source group: `group-004935-579f7f2ee1c9`
Grouped report: `Docs/researches/groups/group-004935-579f7f2ee1c9_research.md`

## `sources/llvm-project/clang/lib/Headers/hlsl.h`
Purpose: umbrella public HLSL header for Clang. It assembles basic types, traits, intrinsic declarations/definitions, compatibility overloads, and optional SPIR-V helpers.

Important symbols/configuration:
- Clang-only warning suppression around the header body:
  - ignores `-Whlsl-dxc-compatability`
- Includes:
  - `hlsl/hlsl_basic_types.h`
  - `hlsl/hlsl_detail.h`
  - `hlsl/hlsl_alias_intrinsics.h`
  - `hlsl/hlsl_compat_overloads.h` only when `__HLSL_VERSION <= __HLSL_202x`
  - `hlsl/hlsl_intrinsics.h`
  - `hlsl/hlsl_spirv.h` only under `__spirv__`

Dependencies/integration role:
- This is the entrypoint user code is expected to include.
- Include order matters: type aliases and traits come before alias/inline intrinsic definitions.

Risks:
- Compatibility overloads are version-gated; behavior and overload set differ by HLSL language mode.
- Diagnostic suppression hides DXC-compat warnings inside these headers by design, so frontend regressions may be less visible during header compilation.

Study notes:
- Use this file as the dependency map for the HLSL header subsystem.
- The split between `alias_intrinsics` and `intrinsics` is important: some operations map directly to builtins, others are header-only implementations.
