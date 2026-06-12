# Research: sources/gcc/libstdc++-v3/testsuite/util/hash_fn/string_ranged_probe_fn.hpp

## Purpose
This class combines a string-prefix hash adaptor with a probe function for open-addressing tests.

## Important APIs/Data Structures
- Template `string_ranged_probe_fn<Comb_Fn, Probe_Fn> : public Probe_Fn, public Comb_Fn`.
- State member `_M_limit`.
- Overloads `operator()(const std::string&)` and `operator()(const std::string&, size_t hash, size_t i)`.
- Supports `swap`, `notify_resized`, `name()`, and `desc()`.

## Control Flow
- `notify_resized` updates the base combiner and recomputes `_M_limit` using `dna_str_limit`.
- The one-argument call hashes a bounded string prefix and feeds the result to `Comb_Fn`.
- The three-argument call computes a probe step as `comb_fn::operator()(hash + probe_fn::operator()(i))`.

## Dependencies
- Includes `<string>`.
- Relies on the same naming helper family as the ranged hash adaptor and on `dna_str_limit` even though that header is not included directly here.

## Integration Points
- Intended for PBDS `gp_hash_table` tests that need both a combined range hash and a separate probe sequence on string keys.

## Risks
- This file relies on transitive visibility of `dna_str_limit` and `detail::comb_hash_fn_string_form`; that coupling is fragile.
- It assumes `Comb_Fn` and `Probe_Fn` provide `swap`, `notify_resized`, and the expected call operators.

## Test/Build Signals
- No direct runtime test.
- Integration failures show up when ranged-probe PBDS types are instantiated.
