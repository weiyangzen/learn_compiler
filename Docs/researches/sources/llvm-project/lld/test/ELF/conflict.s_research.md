# Research: sources/llvm-project/lld/test/ELF/conflict.s

## Purpose
Covers duplicate symbol diagnostics for regular object files, demangling toggles, and archive-member attribution.

## Important APIs/Data Structures
Defines duplicate symbols `_Z3muldd` and `foo`, uses `--demangle`/`--no-demangle`, creates an archive from `Inputs/conflict.s`, and forces extraction with `-u baz`.

## Control Flow
The same object linked twice must fail with demangled and raw symbol names depending on option order. A second failing link through an archive verifies diagnostics mention `in archive` for the extracted member.

## Dependencies
Requires x86, `llvm-mc`, `llvm-ar`, `ld.lld`, and `FileCheck`; companion input is `Inputs/conflict.s`.

## Integration Points
Exercises duplicate-symbol reporting, option-order parsing for demangling, and lazy archive extraction diagnostics.

## Risks
Diagnostics are user-facing and easy to regress through wording, demangler state, or missing archive context.

## Test/Build Signals
Checked outputs show `mul(double, double)` by default, `_Z3muldd` under `--no-demangle`, stable option-order precedence, and archive-qualified duplicate locations.
