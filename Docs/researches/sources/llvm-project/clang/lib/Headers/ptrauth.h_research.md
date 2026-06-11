# Research: sources/llvm-project/clang/lib/Headers/ptrauth.h

Source group: `group-004940-4438ea1fe7f5`
Grouped report: `Docs/researches/groups/group-004940-4438ea1fe7f5_research.md`

## `sources/llvm-project/clang/lib/Headers/ptrauth.h`
Purpose: public Clang pointer-authentication API surface, mapping portable macros onto ptrauth builtins when available and to inert fallbacks otherwise.

Important symbols/configuration:
- Defines `ptrauth_key` enum and aliases for code/data/function/vtable/ObjC/init-fini signing classes.
- Defines `ptrauth_extra_data_t` and `ptrauth_generic_signature_t` as `uintptr_t`-sized types.
- Feature gate: `__has_feature(ptrauth_intrinsics) || defined(__PTRAUTH__)`.
- Key macros include `ptrauth_strip`, `ptrauth_sign_constant`, `ptrauth_sign_unauthenticated`, `ptrauth_auth_and_resign`, `ptrauth_auth_data`, `ptrauth_string_discriminator`, `ptrauth_type_discriminator`, `ptrauth_sign_generic_data`.
- Also defines ABI-facing qualifiers/macros for C++ vtables and Objective-C metadata pointers.

Dependencies:
- Relies entirely on Clang builtins like `__builtin_ptrauth_*` when enabled.
- Otherwise uses statement-expression fallback macros returning passthrough values or zero discriminators/signatures.

Integration role:
- Central compatibility layer letting source use ptrauth in portable headers while still compiling on non-ptrauth targets.
- Encodes ABI policy constants for Objective-C and init/fini pointer signing.

Risks:
- Fallback mode preserves types and buildability but removes actual security semantics.
- Null-pointer handling is explicitly tricky: authenticating signed-null/all-zero patterns can trap or differ from logical null checks.
- Many macros require compile-time constant keys/data/types; misuse may fail at compile time in real ptrauth builds.

Study notes:
- The file is both API documentation and ABI policy definition.
- Distinguish “real builtin-backed auth/sign” macros from “non-ptrauth no-op compatibility” macros.
- The ObjC/C++ qualifier macros are important because they affect emitted pointer qualifiers, not just runtime helper calls.
