# Research: sources/linux/arch/alpha/include/asm/cmpxchg.h

## Purpose
`cmpxchg.h` implements Alpha atomic exchange and compare-exchange primitives for 8-, 16-, 32-, and 64-bit objects, providing the foundation for higher-level atomic, local, and synchronization helpers.

## Important APIs/data structures
- Width-specific exchange helpers: `____xchg_u8/u16/u32/u64`.
- Width-specific compare-exchange helpers: `____cmpxchg_u8/u16/u32/u64`.
- Dispatchers: `____xchg(...)`, `____cmpxchg(...)` with bad-pointer fallback symbols.
- Public macros: `xchg_local`, `arch_cmpxchg_local`, `arch_cmpxchg64_local`, `arch_xchg`, `arch_cmpxchg`, `arch_cmpxchg64`.
- Ordering is added around the fully ordered variants with `smp_mb()` before and after the primitive.

## Control flow
Each primitive uses Alpha LL/SC loops. Sub-word variants align to a containing 64-bit word, extract/mask/insert the target lane, and retry until the conditional store succeeds. Compare-exchange variants branch around the store when the observed value does not match `old`. The public ordered macros wrap the low-level primitive with full memory barriers.

## Dependencies
- `smp_mb()` and build-bug helpers supplied through broader kernel includes.
- Alpha LL/SC and byte-lane extraction/insertion instructions.

## Integration points
- Used directly by `atomic.h`, `local.h`, and any Alpha code needing lock-free exchange/CAS.
- Supplies the architecture hooks expected by the generic atomic API.

## Risks
- Sub-word atomics are implemented via aligned 64-bit word surgery, so any mistake in masking/address math would corrupt neighboring bytes.
- The bad-pointer paths intentionally fail at link time, meaning misuse is caught late in the build, not at preprocess time.
- Performance depends on LL/SC forward progress under contention.

## Test/build signals
- Broad build coverage through atomic/local users.
- Runtime correctness appears in refcounting, lock-free algorithms, and synchronization primitives using `cmpxchg`/`xchg`.
