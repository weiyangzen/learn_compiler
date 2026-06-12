# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sancov_flags.h

## Purpose
Declares sanitizer coverage runtime flags and initialization API.

## Important APIs/Data Structures
Defines struct `SancovFlags` by expanding `SANCOV_FLAG` entries, declares global `sancov_flags_dont_use_directly`, inline accessor `sancov_flags()`, `InitializeSancovFlags`, and weak C hook `__sancov_default_options`.

## Control Flow
The header has no runtime control flow except inline access to the global flags object. `SetDefaults` is declared for implementation in the `.cpp` file.

## Dependencies
Depends on sanitizer flag parser and internal definitions for weak/interface attributes and flag field types.

## Integration Points
Included by sanitizer coverage runtime code and `sancov_flags.cpp`. Users can provide `__sancov_default_options` to set default coverage options.

## Risks
The global accessor exposes mutable process-wide flags. Adding fields changes all macro expansion sites and requires compatibility with the parser.

## Test/Build Signals
Coverage runtime builds validate declarations. Tests that parse `SANCOV_OPTIONS` validate the weak hook and accessor flow.

