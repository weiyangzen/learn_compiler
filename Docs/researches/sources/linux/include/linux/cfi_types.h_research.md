# Research: sources/linux/include/linux/cfi_types.h

## Purpose
Defines assembly/linkage macros that emit CFI type metadata for typed symbols and functions when kernel CFI/clanging support requires it.

## Important APIs/Data Structures
- `__CFI_TYPE(name)` names the CFI type symbol associated with a function/symbol.
- `SYM_TYPED_ENTRY()` and `SYM_TYPED_START()` wrap assembly symbol declarations with type metadata.
- `SYM_TYPED_FUNC_START()` is a function-specific typed start helper.
- `DEFINE_CFI_TYPE(name, func)` emits a type record for `name` based on `func`.

## Control Flow
There is no runtime control flow. During assembly/preprocessing, macros emit extra symbols or aliases that the linker and CFI runtime use for type checking.

## Dependencies
Includes `linux/linkage.h` and depends on configuration/compiler support to choose active or fallback macro forms.

## Integration Points
Architecture assembly and low-level entry code can use these macros so indirect-call CFI has type information for non-C functions or hand-written symbols.

## Risks
Incorrect type association can either reject legitimate calls or weaken CFI by assigning a broader/wrong type. Macro expansion varies by configuration, so assembly users must remain valid in enabled and disabled builds.

## Test/Build Signals
Build signals include assembler/linker errors for generated symbols. Runtime validation is indirect through CFI-enabled boots, module loading, and absence of false CFI traps on typed assembly entry points.
