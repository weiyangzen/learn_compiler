# Research: sources/gcc/libstdc++-v3/include/backward/hash_fun.h

## Purpose
`backward/hash_fun.h` preserves the SGI-style `__gnu_cxx::hash` functor family used by legacy hash containers such as `hash_map`, `hash_set`, and the old `hashtable` implementation. It supplies a small set of primitive and C-string hash specializations needed by that backward container layer.

## Important APIs and data structures
- Primary template `template<class _Key> struct hash { };`.
- Helper function `__stl_hash_string(const char*)`, which computes a simple rolling hash across a NUL-terminated string.
- Explicit specializations for `char*`, `const char*`, `char`, `unsigned char`, `signed char`, `short`, `unsigned short`, `int`, `unsigned int`, `long`, and `unsigned long`.
- Namespace placement in `__gnu_cxx`, not `std`.

## Control flow
The file provides almost no state and very little branching. Primitive specializations return the value cast to `size_t`, while the two C-string specializations call `__stl_hash_string`. That helper loops byte-by-byte until the terminating NUL, updating the accumulator as `h = 5 * h + *s`. The unspecialized primary template is intentionally empty, so unsupported key types require an additional specialization elsewhere.

## Dependencies
- Includes `<bits/c++config.h>` for configuration/namespace macros.
- Uses `std::size_t`.
- Consumed by `backward/hashtable.h` and the deprecated SGI hash-container wrappers.

## Integration points
- Serves as the default hash-policy layer for legacy `__gnu_cxx::hashtable`-based containers.
- Participates in the hosted backward-header set installed by `include/Makefile.am`.
- Separates key hashing policy from the container implementation, allowing old-style containers to remain template-parameterized over hash functors.

## Risks
- The set of built-in specializations is intentionally narrow and reflects historical SGI STL usage, not modern hashing expectations.
- `__stl_hash_string` is simplistic and may provide weak distribution compared with contemporary hashers.
- Raw `char*` hashing is by pointed-to string contents, which is convenient for C strings but easy to misuse if callers expect pointer-identity hashing.

## Test/build signals
- The empty primary template implies tests must validate explicit specialization coverage for the backward containers that rely on it.
- Its inclusion from `hashtable.h` is the strongest build signal: if backward hash containers compile and function, this file is on that path.
