# Research: sources/llvm-project/lld/test/ELF/copy-rel-tls.s

## Purpose
Verifies that TLS symbols are not copy relocated even when they share an address/value with a non-TLS DSO symbol.

## Important APIs/Data Structures
Uses companion DSO symbols `foo` and TLS `tfoo` with the same `st_value`; executable code references only `foo` with `leaq`.

## Control Flow
After building the DSO and executable, `llvm-nm` checks that the DSO contains both symbols but the executable does not acquire `tfoo` through copy relocation/alias propagation.

## Dependencies
Requires x86, `llvm-mc`, `ld.lld`, `llvm-nm`, and `FileCheck`; companion input is `Inputs/copy-rel-tls.s`.

## Integration Points
Covers copy relocation filtering for TLS symbols and symbol alias handling across TLS/non-TLS boundaries.

## Risks
Treating equal-valued TLS and non-TLS symbols as copy-relocation aliases would corrupt TLS semantics in the executable.

## Test/Build Signals
The DSO `nm` output lists both `foo` and `tfoo` at the same address; executable `nm` output must not list `tfoo`.
