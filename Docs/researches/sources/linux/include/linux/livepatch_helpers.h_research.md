# Research: sources/linux/include/linux/livepatch_helpers.h

## Purpose
Provides convenience macros for livepatch modules, including callback registration, static call replacement, and syscall wrapper generation for patched syscall implementations.

## Important APIs/Data Structures
`KLP_OBJNAME` resolves to `__KBUILD_MODNAME` for modules or `vmlinux` otherwise. `KLP_PRE_PATCH_CALLBACK`, `KLP_POST_PATCH_CALLBACK`, `KLP_PRE_UNPATCH_CALLBACK`, and `KLP_POST_UNPATCH_CALLBACK` place callback pointers in `.discard.klp_callback_ptrs` with generated names. `KLP_STATIC_CALL(name)` converts a static call to an indirect call through the static call key. `KLP_SYSCALL_DEFINE1` through `KLP_SYSCALL_DEFINE6` wrap syscall patch definitions.

## Control Flow
Registration macros emit section entries that tooling or livepatch loading can discover. On x86_64, syscall macros create ABI stubs and a `__se_sys*` wrapper before delegating to `__klp_do_sys*`.

## Dependencies
Includes syscall definitions and livepatch metadata. The syscall path is guarded by `CONFIG_X86_64` and depends on syscall wrapper macros such as `__X64_SYS_STUBx`.

## Integration Points
Used directly by livepatch patch source files. It bridges generated livepatch metadata, architecture syscall wrappers, and static call infrastructure.

## Risks
Macro-generated names depend on module/object naming. Syscall wrappers are architecture-specific here. Incorrect use of `KLP_STATIC_CALL` can bypass static-call update semantics and should follow tooling recommendations.

## Test/Build Signals
Compilation of a livepatch module using callback and syscall macros is the first signal. Runtime signals include callbacks appearing in generated metadata and patched syscall ABI compatibility on x86_64.
