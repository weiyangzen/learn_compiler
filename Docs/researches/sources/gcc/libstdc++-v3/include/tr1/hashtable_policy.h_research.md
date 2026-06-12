# Research: sources/gcc/libstdc++-v3/include/tr1/hashtable_policy.h

## Purpose
This internal policy header supplies the reusable building blocks behind TR1 unordered containers: node layouts, iterators, range hashing, prime-based rehash policy, map-specific behavior, and hash-code handling.

## Important APIs/data structures
- `_Hash_node<_Value, true/false>`: node variants with or without cached hash codes.
- `_Node_iterator[_base]` and `_Hashtable_iterator[_base]`: bucket-local and global forward iterators.
- `_Mod_range_hashing`: computes `hash % bucket_count`.
- `_Default_ranged_hash`: tag signaling that `_H1` and `_H2` should be composed by `_Hashtable`.
- `_Prime_rehash_policy`: stores `_M_max_load_factor`, `_M_growth_factor`, and `_M_next_resize`; exports `_M_next_bkt`, `_M_bkt_for_elements`, `_M_need_rehash`.
- `_Map_base`: conditionally provides `mapped_type` and `operator[]` for map-like hashtables with unique keys.
- `_Rehash_base`: conditionally provides `max_load_factor()` accessors for prime-policy tables.
- `_Hash_code_base`: specializes hash/equality/extractor behavior for ranged-hash vs composed-hash and cached vs uncached hash-code modes.

## Control flow
- `__distance_fw` returns `0` for input iterators and `std::distance` for forward iterators so callers can pre-size opportunistically.
- Global iterators advance within a chain and then call `_M_incr_bucket`, which skips empty buckets until it reaches the sentinel.
- `_Prime_rehash_policy::_M_need_rehash` compares pending element count against `_M_next_resize`; if needed it grows to at least the next prime satisfying load-factor and growth constraints.
- `_Map_base::operator[]` hashes the key, searches the bucket, and inserts `std::make_pair(__k, mapped_type())` when absent.
- `_Hash_code_base` specializations decide how hash codes are computed, stored, copied, and compared, including the optimization where cached hash codes gate equality checks.

## Dependencies
- Uses standard iterator traits, `std::distance`, `std::lower_bound`, `std::max`, `std::make_pair`, and GNU conditional-type helpers.
- Refers to `extern const unsigned long __prime_list[]`, which is defined elsewhere.
- Designed specifically to be inherited by `_Hashtable` in `tr1/hashtable.h`.

## Integration points
- `tr1/hashtable.h` inherits these policy classes directly to synthesize its API and internals.
- `tr1/unordered_map.h` depends on `_Map_base` exposing `operator[]`.
- Container instantiations choose between cached and uncached node/hash behavior through the template boolean parameters.

## Risks
- Cached-hash and uncached-hash variants have materially different node layouts and compare paths, so mismatched assumptions would be ABI- or correctness-sensitive.
- `_Prime_rehash_policy` caches `_M_next_resize` in a mutable field, so behavior depends on maintaining that side state correctly.
- `_Map_base::operator[]` default-constructs `mapped_type`, which can be expensive or invalid for some user types.

## Test/build signals
- The file deliberately omits a standalone include guard because it is expected to be included from controlled internal headers.
- The comments document policy combinations explicitly, including one intentionally undefined combination: ranged hash plus cached hash code.
- No build rules are present; coverage comes from any build using TR1 unordered containers and their map/set specializations.
