# Research: sources/llvm-project/lld/test/COFF/Inputs/loadconfig-arm64ec.s

## Purpose
Defines a richer ARM64EC/ARM64X load config and CHPE metadata fixture. It exercises hybrid image metadata, guard-cf pointers, security cookie handling, and ARM64X helper symbol references.

## Important APIs/Data Structures
Key structures are `_load_config_used` in `.00cfg`, guard check/dispatch function pointer symbols, `__security_cookie`, `__chpe_metadata`, and many CHPE/ARM64X metadata references such as `__hybrid_code_map`, `__arm64x_redirection_metadata`, `__hybrid_auxiliary_iat`, and helper dispatch/check symbols.

## Control Flow
lld consumes `_load_config_used`, resolves guard and CHPE metadata RVAs, and emits a hybrid load config suitable for ARM64EC tests. The zero-valued helper labels provide concrete symbol targets for metadata fields.

## Dependencies
Depends on ARM64EC/ARM64X COFF conventions, PE load config field offsets, CHPE metadata layout, and lld's hybrid image support.

## Integration Points
Used by load-config and ARM64EC tests that inspect hybrid metadata fields and guard dispatch support in produced images.

## Risks
The structure is offset-sensitive and contains many symbol names with platform-defined meaning. Removing a placeholder helper can shift metadata or create undefined symbols in tests.

## Test/Build Signals
Validation should show `_load_config_used`, `__chpe_metadata`, security cookie, guard pointers, and ARM64X helper RVAs represented at expected offsets.

