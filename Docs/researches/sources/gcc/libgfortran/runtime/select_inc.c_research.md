# Research: sources/gcc/libgfortran/runtime/select_inc.c

## Purpose
Defines the generic binary-search implementation behind character `SELECT` dispatch tables. It is a template include file parameterized by character type and symbol suffix macros.

## Important APIs/data structures
- Template-generated `select_struct` contains `low`, `low_len`, `high`, `high_len`, and `address`.
- Template-generated `select_string(select_struct *table, int table_len, const CHARTYPE *selector, gfc_charlen_type selector_len)`.
- Relies on a `compare_string` helper symbol that is also macro-suffixed per instantiation.

## Control flow
- Returns `-1` for empty tables.
- Optionally strips a leading default entry where both bounds are `NULL`.
- Checks special unbounded-low and unbounded-high edge entries first.
- For the remaining bounded range entries, performs a binary search on lower bounds.
- After the search, it validates the selected lower-bound candidate’s upper bound before returning its jump address, else falls back to the default jump target.

## Dependencies
- Assumes `CHARTYPE`, `SUFFIX`, and `compare_string` are defined by the includer.
- Uses `libgfortran` string comparison semantics indirectly via `compare_string`.

## Integration points
- Included by `select.c` to materialize character-kind-specific versions of the same algorithm.
- Consumed by compiler-generated select tables that must already be sorted in the expected bound order.

## Risks
- Correctness depends on caller-supplied table ordering and bound conventions; malformed tables can yield incorrect branches without internal validation.
- Because it is a template include, symbol naming and macro hygiene are critical.

## Test/build signals
- Boundary tests matter: default-only tables, open-ended first/last ranges, exact lower-bound matches, upper-bound acceptance, and no-match fallback.
- Since this is a shared template, one test matrix can validate multiple generated character-kind variants.
