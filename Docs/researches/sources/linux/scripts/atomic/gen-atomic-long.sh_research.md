# Research: sources/linux/scripts/atomic/gen-atomic-long.sh

## Purpose

`gen-atomic-long.sh` generates `include/linux/atomic/atomic-long.h`, the raw `atomic_long_t` compatibility layer that maps long-width atomic operations to either `atomic64_t` or `atomic_t` depending on `CONFIG_64BIT`.

## Important APIs and Data Structures

- Sources `atomic-tbl.sh` for metadata, parameter rendering, and kerneldoc.
- `gen_cast()` and `gen_args_cast()` cast pointer parameters to the concrete `atomic_t` or `atomic64_t` pointer type used on the active word size.
- `gen_proto_order_variant()` emits `raw_atomic_long_*` inline wrappers.
- Generated typedefs map `atomic_long_t` and `ATOMIC_LONG_INIT()` to 64-bit or 32-bit atomic primitives.

## Control Flow

The script prints a generated-file prologue and include guard, emits the `CONFIG_64BIT` typedef and init macro selection, then iterates through `atomics.tbl`. Each operation becomes a `raw_atomic_long_*` wrapper that calls `raw_atomic64_*` on 64-bit builds or `raw_atomic_*` on 32-bit builds, casting pointer arguments where needed.

## Dependencies

It depends on `atomic-tbl.sh`, `atomics.tbl`, generated raw atomic and atomic64 headers, `<asm/types.h>`, `CONFIG_64BIT`, and the availability of `atomic_cond_read_*` aliases for both widths.

## Integration Points

`gen-atomics.sh` writes this output to `include/linux/atomic/atomic-long.h`. Other atomic headers and kernel users include it to get word-sized atomic operations without duplicating 32-bit and 64-bit implementations.

## Risks

Pointer casts must preserve the intended object representation on both word sizes. Missing raw atomic64 support or generic atomic64 configuration errors surface through generated wrappers. Metadata mismatches can produce `atomic_long` APIs that do not align with the corresponding `atomic` and `atomic64` APIs.

## Test and Build Signals

Signals include clean generated output, successful 32-bit and 64-bit kernel builds, correct `atomic_long_t` typedef selection, and atomic operation tests that compare `atomic_long` behavior against native-width atomic operations.
