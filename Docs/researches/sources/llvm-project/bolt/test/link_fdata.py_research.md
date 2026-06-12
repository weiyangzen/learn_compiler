# Research: sources/llvm-project/bolt/test/link_fdata.py

## Purpose
This Python helper converts symbolic `FDATA`-style directives embedded in tests into concrete profile data by resolving symbols from a compiled object or executable.

## Important APIs and Data Structures
Important regexes are `prefix_pat`, `fdata_pat`, `preagg_pat`, `nolbr_pat`, and `replace_pat`. Core helpers are `evaluate_symbol()` for anchor-relative or absolute symbol expansion and `replace_symbol()` for pre-aggregated profile substitution.

## Control Flow
The script parses arguments, extracts prefixed profile lines from the input source, runs `nm`/`llvm-nm` on the object, builds a symbol map, evaluates `#symbol#` placeholders, and writes an fdata/preaggregated/no-LBR output file.

## Dependencies
It depends on Python standard modules, an `nm`-compatible tool, BOLT fdata textual formats, and source comments using escaped spaces/backslashes correctly.

## Integration Points
It is registered as the `link_fdata` lit substitution by BOLT's test config and is used by many profile-driven BOLT tests.

## Risks
Risks include fragile text parsing, symbol names with unusual whitespace, duplicate symbols, and differences between GNU nm and llvm-nm synthetic/special symbol output.

## Test/Build Signals
Signals are successful helper execution and generated fdata accepted by `llvm-bolt` or `perf2bolt`. Assertion failures intentionally flag malformed directives or missing symbols.
