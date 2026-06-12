# Research: sources/llvm-project/lldb/source/Plugins/SymbolLocator/SymStore/SymbolLocatorSymStoreProperties.td

## Purpose
Defines user-facing settings for the SymStore symbol locator.

## Important APIs/data structures
Defines `SymStoreURLs` as an array, `CachePath` as a string, and `TLSCertFingerprint` as a string under `plugin.symbol-locator.symstore`.

## Control flow
TableGen emits property definitions and enum indexes. The implementation reads these settings through generated property indexes and combines them with environment symbol paths.

## Dependencies
Includes `PropertiesBase.td` and depends on local CMake TableGen rules.

## Integration points
`urls` appends configured stores after `_NT_SYMBOL_PATH`; `cache` supplies a default download cache; `tls-cert-fingerprint` allows pinned self-signed HTTPS certificate use where supported.

## Risks
The `urls` description mentions local directories, while implementation also accepts HTTP/HTTPS URLs. Fingerprint text says lowercase hex, while implementation accepts any hex case and lowers it.

## Test/build signals
Build should generate property includes. Tests should validate setting paths, defaults, array parsing, and fingerprint string handling.
