# Research: sources/gcc/libgfortran/intrinsics/random.c

## Purpose
This file implements the standard `RANDOM_NUMBER` and `RANDOM_SEED` intrinsic family for scalar and array outputs across multiple real and unsigned integer kinds, using a higher-quality generator than the legacy `rand.c` path.

## Important APIs/Data Structures
The central state type is `prng_state { bool init; uint64_t s[4]; }`. Key helpers include `get_rand_state`, `prng_next`, `jump`, `splitmix64`, `getosrandom`, `init_rand_state`, the `rnumber_*` converters, array fillers `arandom_*`, and seeding interfaces `random_seed_i4` and `random_seed_i8`. Global state is split between a mutex-protected `master_state` and per-thread state accessed through `rand_state_key`.

## Control Flow
At initialization time, `master_state` is seeded from OS entropy or a time/PID fallback, then advanced with `jump` so each thread can start from a nonoverlapping subsequence. Scalar and array `random_*` entry points lazily initialize the calling thread’s state, pull 64-bit words from `prng_next`, and either convert them into `[0,1)` reals with radix-aware masking or expose high bits directly as unsigned integers. `random_seed_*` supports the standard SIZE/PUT/GET modes, scrambles externally visible seed material with XOR keys, validates rank and extent of seed arrays, and can also reset the generator to a processor-dependent seed when called without arguments.

## Dependencies
It depends on `libgfortran.h`, `<gthr.h>`, `<string.h>`, optional `<unistd.h>`, `<sys/random.h>`, `<fcntl.h>`, `time_1.h`, MinGW entropy/process helpers, descriptor macros, and constructor/destructor support for thread keys and mutex initialization.

## Integration Points
This file is the main RNG subsystem for standards-based Fortran random intrinsics. It deliberately coexists with `rand.c`, but uses a separate generator and state model. Compiler-lowered `RANDOM_NUMBER` and `RANDOM_SEED` calls depend on its exact array-rank validation and seed-size ABI.

## Risks
This is one of the most complex files in the set. Risks include thread-local state management, entropy-source portability, seed scrambling/unscrambling correctness, and consistency of stream splitting through `jump`. The file also contains broad repeated array-fill loops for each kind, which increases maintenance surface. A noteworthy source-quality signal is that the file is large enough for subtle drift between similar routines even when the high-level algorithm is sound.

## Test/Build Signals
Build coverage is heavily feature-macro driven, especially around thread support, entropy APIs, and optional real/integer kinds. Runtime tests should cover scalar and array generation for all available kinds, deterministic PUT/GET seed roundtrips, thread independence, fallback entropy paths, and rank/extent validation errors in `RANDOM_SEED`.
