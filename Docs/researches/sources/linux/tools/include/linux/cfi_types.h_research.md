# Research: sources/linux/tools/include/linux/cfi_types.h

## Purpose
Provides Clang CFI/KCFI type annotation macros for assembly and C contexts, with stubs when CFI is disabled.

## Important APIs/data structures
Assembly `SYM_TYPED_ENTRY`, `SYM_TYPED_START`, `SYM_TYPED_FUNC_START`, `__CFI_TYPE`, and C-side `DEFINE_CFI_TYPE` under `CONFIG_CFI`.

## Control flow
In assembly with CFI enabled, typed symbol starts emit a `__kcfi_typeid_*` word before the function label. In C, `DEFINE_CFI_TYPE` forces the referenced function addressable and emits a 32-bit type ID into `.data..ro_after_init`.

## Dependencies
Includes `linux/linkage.h` for assembly linkage macros and relies on `__ADDRESSABLE`, `u32`, assembler section directives, and compiler-generated KCFI symbols when enabled.

## Integration points
Supports objtool and assembly code that need type metadata compatible with kernel CFI expectations.

## Risks
Macros are mostly absent when `CONFIG_CFI` is disabled. Incorrect use can create missing-symbol assembler or linker errors.

## Test/build signals
Build assembly and C users with `CONFIG_CFI` both enabled and disabled; inspect emitted type sections in enabled builds.
