# Research: sources/linux/scripts/atomic/atomic-tbl.sh

## Purpose

`atomic-tbl.sh` is the shared shell library for Linux atomic header generators. It interprets rows from `atomics.tbl`, maps compact metadata letters into return types, memory-order variants, function names, parameters, and kerneldoc/fallback template selections.

## Important APIs and Data Structures

- Metadata predicates: `meta_in()`, `meta_has_ret()`, `meta_has_acquire()`, `meta_has_release()`, `meta_has_relaxed()`, and `meta_is_implicitly_relaxed()` classify operation variants.
- Template lookup: `find_template()`, `find_fallback_template()`, and `find_kerneldoc_template()` search `${ATOMICDIR}/fallbacks` and `${ATOMICDIR}/kerneldoc` from most-specific to general names.
- Signature helpers: `gen_ret_type()`, `gen_ret_stmt()`, `gen_param_name()`, `gen_param_type()`, `gen_param()`, `gen_params()`, and `gen_args()`.
- Documentation and variant drivers: `gen_desc_return()`, `gen_template_kerneldoc()`, `gen_kerneldoc()`, `gen_proto_order_variants()`, `gen_proto_variants()`, and `gen_proto()`.

## Control Flow

Generator scripts source this file after setting `ATOMICDIR`. For each `atomics.tbl` row, the caller invokes `gen_proto()` with a metadata string, operation name, atomic type, integer type, and parameter descriptors. `gen_proto()` splits metadata into one-letter operation classes, derives fetch/return naming with `gen_proto_variants()`, then delegates to a generator-provided `gen_proto_order_variant()` for each required memory-order suffix.

Template helpers compute function signatures and documentation substitutions, then source the selected template file. Missing kerneldoc falls back to a generated comment saying no kerneldoc is available.

## Dependencies

The library assumes POSIX shell functions, `grep`, `printf`, and the `ATOMICDIR` layout containing `fallbacks/` and `kerneldoc/`. It depends on the format of `atomics.tbl`, where argument descriptors use compact prefixes such as `i`, `p`, `v`, and `cv`.

## Integration Points

It is sourced by `gen-atomic-fallback.sh`, `gen-atomic-instrumented.sh`, `gen-atomic-long.sh`, and `gen-rust-atomic-helpers.sh`. Those scripts provide the concrete `gen_proto_order_variant()` implementation while relying on this file for consistent metadata interpretation and naming across all generated atomic APIs.

## Risks

The metadata letters are a compact ABI between `atomics.tbl` and all generator scripts; a wrong predicate can silently create missing or extra memory-order variants. Template lookup chooses the first existing file in a specificity order, so incorrectly named templates can affect a whole operation family. The shell code prints generated C directly, so whitespace and quoting mistakes can break generated headers.

## Test and Build Signals

Useful signals are successful execution of `scripts/atomic/gen-atomics.sh`, stable generated header hashes, and clean compilation of generated atomic headers across 32-bit, 64-bit, generic atomic64, KCSAN, KASAN, and Rust-helper configurations.
