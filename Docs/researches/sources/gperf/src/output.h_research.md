# Research: sources/gperf/src/output.h

## Purpose
`output.h` declares the `Output` class, which is responsible for converting optimized keyword/hash data into emitted C or C++ source code. It is the final code-generation stage after search has produced key positions, associated values, duplicates, and hash ordering.

## Important APIs/data structures
- Forward declarations:
  - `struct Output_Constants`
  - `struct Output_Compare`
- `class Output`
  - Constructor takes the optimized keyword list plus all contextual material needed for code generation: user struct declarations, verbatim blocks, charset dependency flag, key length bounds, hash configuration, key positions, `alpha_inc`, duplicate counts, alphabet size, and `asso_values`.
  - `void output()`: top-level generation entry point.
- Key internal state:
  - `_head`: `KeywordExt_List*` sorted/optimized keyword stream.
  - `_struct_decl`, `_return_type`, `_struct_tag`: type information for generated API.
  - `_verbatim_declarations`, `_verbatim_code`: passthrough user code fragments.
  - `_hash_includes_len`, `_key_positions`, `_alpha_inc`, `_asso_values`: core hash-function ingredients.
  - `_min_hash_value`, `_max_hash_value`: derived hash range for table layout.

## Control flow
The public flow is simple: construct `Output`, then call `output()`. Internally, the class breaks generation into phases:
- compute hash bounds,
- output constants and helper tables,
- generate hash function,
- generate keyword tables/pools/lookup arrays,
- generate the lookup function body and final emitted program text.

The header exposes this decomposition through private helpers such as `compute_min_max`, `output_hash_function`, `output_keyword_table`, `output_lookup_array`, `output_lookup_tables`, and `output_lookup_function`.

## Dependencies
- `keyword-list.h` for `KeywordExt_List`.
- `positions.h` for copied key-position metadata.
- The implementation relies on the global `option` object from `options.h`, though this header keeps that dependency indirect.

## Integration points
- Consumes the result of `Search` from `search.cc`: sorted keywords, duplicates, alpha increments, and associated values.
- Emits generated API names and behavior according to `Options`.
- Uses version information indirectly in `output.cc` to stamp generated code.
- Must match data layout conventions expected by generated lookup code, especially `KeywordExt::_final_index` and duplicate chains.

## Risks
- The constructor surface is broad and positional, so call sites can miswire arguments easily.
- Generated code correctness depends on hidden invariants documented in the implementation: sorted keywords, duplicate-chain structure, and collision-free hash values.
- The class mixes source-template fragments and computed tables, so line-number and type consistency are fragile integration points.

## Test/build signals
- Successful compilation requires consistent declarations with `output.cc` helper structs and methods.
- Tests should verify both code-generation styles declared here: table-based lookup and switch-based lookup, with and without user types, duplicates, and PIC string pools.
- The header shape signals that integration tests should validate the generated code, not just the `Output` methods in isolation.
