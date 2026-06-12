# Research: sources/gcc/libstdc++-v3/testsuite/util/hash_fn/string_ranged_hash_fn.hpp

## Purpose
This class adapts a combinational range-hashing policy to string keys by hashing only a prefix whose length is derived from the current table size.

## Important APIs/Data Structures
- Template `string_ranged_hash_fn<Comb_Fn> : public Comb_Fn`.
- State member `_M_limit`.
- APIs: `operator()(const std::string&)`, `swap`, `notify_resized`, static `name()`, and static `desc()`.
- Exposes typedefs `comb_fn` and `string_form`.

## Control Flow
- `notify_resized(new_size)` forwards to `Comb_Fn::notify_resized` and recomputes `_M_limit` via `dna_str_limit`.
- `operator()` hashes at most `_M_limit` characters with the same base-5 accumulation used elsewhere, then passes the result through `Comb_Fn::operator()`.
- `swap` exchanges `_M_limit` and base-state with another instance.

## Dependencies
- Includes `<string>` and `<hash_fn/dna_str_limit.hpp>`.
- Assumes access to `detail::comb_hash_fn_string_form<comb_fn>` for naming.

## Integration Points
- Designed for PBDS ranged-hash tests where the table's resizing policy informs how much of the string is worth inspecting.

## Risks
- It assumes `Comb_Fn` provides `operator()(size_t)`, `notify_resized`, and `swap`.
- Prefix-only hashing can intentionally increase collisions if `_M_limit` remains small.

## Test/Build Signals
- No standalone tests.
- Correct operation is exercised through ranged-hash PBDS benchmarks and regression tests.
