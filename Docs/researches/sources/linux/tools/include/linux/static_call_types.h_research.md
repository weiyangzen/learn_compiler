# Research: sources/linux/tools/include/linux/static_call_types.h

## Purpose

`static_call_types.h` defines the shared type and symbol-name machinery for Linux static calls in tools-visible headers. It supports code that needs to parse, declare, or reference static-call keys and trampolines without embedding the full runtime patching logic.

## Important APIs/Data Structures

The header defines key/trampoline prefixes (`STATIC_CALL_KEY_PREFIX`, `STATIC_CALL_TRAMP_PREFIX`), string forms, symbol builders (`STATIC_CALL_KEY()`, `STATIC_CALL_TRAMP()`), site flags (`STATIC_CALL_SITE_TAIL`, `STATIC_CALL_SITE_INIT`, `STATIC_CALL_SITE_FLAGS`), `struct static_call_site`, `DECLARE_STATIC_CALL()`, and `struct static_call_key`. The shape of `struct static_call_key` changes with `CONFIG_HAVE_STATIC_CALL` and `CONFIG_HAVE_STATIC_CALL_INLINE`.

## Control Flow

Preprocessor configuration selects whether `static_call(name)` resolves to a trampoline address or to the function pointer stored in the key. Inline static-call builds mark keys addressable so external tooling can build the `.static_call_sites` section.

## Dependencies

The file includes `<linux/types.h>`, `<linux/stringify.h>`, and `<linux/compiler.h>`. It also depends on macros such as `__PASTE()` and `__ADDRESSABLE()` from compiler support headers.

## Integration Points

It integrates static-call-aware code, modules, objtool/compiler-plugin metadata, and symbol naming conventions. Tools that inspect kernel objects can use these definitions to recognize generated key and trampoline symbols.

## Risks

The structure layout is configuration-sensitive. Mismatched config assumptions can make tools parse keys or site tables incorrectly. Static calls also depend on external tooling to generate site tables; this header only defines the contract.

## Test/Build Signals

Signals include compile coverage for configurations with and without `CONFIG_HAVE_STATIC_CALL` and `CONFIG_HAVE_STATIC_CALL_INLINE`, plus object-inspection tests that verify expected key/trampoline symbol names and static-call site flag decoding.
