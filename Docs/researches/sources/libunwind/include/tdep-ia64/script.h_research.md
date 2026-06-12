# Research: sources/libunwind/include/tdep-ia64/script.h

## Purpose
Defines the IA-64 unwind script cache layout used to memoize decoded procedure-unwind behavior for faster repeated unwinding.

## Important APIs/Data Structures
- Cache sizing macros: `IA64_LOG_UNW_CACHE_SIZE`, `IA64_UNW_CACHE_SIZE`, `IA64_LOG_UNW_HASH_SIZE`, `IA64_UNW_HASH_SIZE`.
- `unw_hash_index_t` is the bucket index type.
- `struct ia64_script_insn` stores one decoded unwind pseudo-instruction with opcode, destination, and value.
- `IA64_MAX_SCRIPT_LEN` derives from `IA64_NUM_PREGS + 1`.
- `struct ia64_script` stores target IP, predicate mask/value, proc info, LRU/hash chains, hinting, ABI marker, and an instruction array.
- `struct ia64_script_cache` adds an `atomic_flag busy`, LRU head/tail, hash table, generation number, and fixed script buckets.
- Declares `ia64_cache_proc_info` and `ia64_get_cached_proc_info`.

## Control Flow
- Cache lookup is expected to hash by instruction pointer and follow collision chains.
- LRU metadata supports eviction and reuse of fixed cache buckets.
- Callers request cached proc info or insert newly decoded results via the declared helper functions.

## Dependencies
- Includes `<stdatomic.h>`.
- Depends on `unw_word_t`, `unw_proc_info_t`, `IA64_NUM_PREGS`, and `struct cursor` from adjacent IA-64 headers.

## Integration Points
- Included directly by `tdep-ia64/libunwind_i.h`.
- Forms the performance layer between procedure-info discovery and repeated frame stepping on IA-64.

## Risks
- Fixed-size caches can thrash under broad code footprints.
- Correctness depends on generation tracking and busy-flag coordination; stale cached scripts could mis-unwind if code mappings change.
- IA-64 predicate-sensitive unwind behavior means cache keys must reflect `pr_mask` and `pr_val` accurately.

## Test/Build Signals
- Build signal: IA-64 compile units see consistent cache structures and exported helper declarations.
- Runtime signal: repeated unwinding over the same procedures shows cache hits without changing unwind results.
