# Research: sources/linux/include/linux/livepatch_external.h

## Purpose
Declares external livepatch metadata shared with patch creation tooling, especially section/symbol prefixes, callback naming, compact function/object descriptors, and callback function types.

## Important APIs/Data Structures
Constants include `KLP_RELOC_SEC_PREFIX`, `KLP_SYM_PREFIX`, and callback prefixes for pre/post patch and unpatch symbols. `struct klp_callbacks` carries optional lifecycle hooks. `struct klp_func_ext` and `struct klp_object_ext` are compact external representations consumed by tooling and converted to core livepatch structures.

## Control Flow
Tooling emits metadata using these prefixes and structures. The livepatch module reads the external arrays, converts them to core `klp_func`/`klp_object` lists, and executes callbacks around patch and unpatch operations.

## Dependencies
Includes `linux/types.h` and forward-declares `struct klp_object`.

## Integration Points
Connects objtool/create-diff-object style tooling to the in-kernel livepatch core. It is also included by `livepatch.h` and `livepatch_helpers.h`.

## Risks
Callback behavior is asymmetric: only pre-patch is unconditional, while later callbacks depend on successful earlier phases. Prefix or field mismatches between tooling and kernel parsing can make generated patches unloadable.

## Test/Build Signals
Build signals are successful compilation of livepatch modules using the metadata. Runtime signals include callback invocation order, generated relocation sections being found, and correct conversion of external descriptors.
