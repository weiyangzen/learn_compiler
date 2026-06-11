# Research: sources/llvm-project/clang/include/clang/Basic/BuiltinsSPIRVVK.td

Source group: `group-004785-621e512bd5de`
Grouped report: `Docs/researches/groups/group-004785-621e512bd5de_research.md`

## `sources/llvm-project/clang/include/clang/Basic/BuiltinsSPIRVVK.td`
This file adds Vulkan/shader-style SPIR-V builtins on top of the common SPIR-V base.

Important symbols/configuration:
- Includes `BuiltinsSPIRVBase.td`.
- Builtins:
  - `reflect`
  - `faceforward`
  - `refract`
  - `ddx`
  - `ddy`
  - `fwidth`
- Most use `void(...)` with `CustomTypeChecking`, except `reflect`, which is variadic without custom checking.

Dependencies/integration role:
- Vulkan-specific extension layer in the shared `__builtin_spirv_` namespace.
- Uses the base class for spelling and default `NoThrow`.

Risks:
- Heavy use of variadic prototypes means the declarations carry little type information by themselves.
- `reflect` lacking `CustomTypeChecking` while neighboring geometric builtins have it stands out and is worth verifying against intended overload behavior.
- Differential builtins (`ddx`, `ddy`, `fwidth`) have shader-stage semantics not represented here.

Study notes:
- This is a thin declarative layer; the real behavior is almost certainly elsewhere.
- The main value of the file is naming, availability in the frontend, and tagging which builtins need special type checking.
