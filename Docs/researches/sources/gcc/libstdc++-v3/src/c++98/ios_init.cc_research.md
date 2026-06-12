# Research: sources/gcc/libstdc++-v3/src/c++98/ios_init.cc

## Purpose
This file performs actual construction, teardown coordination, flushing, and `stdio` synchronization switching for the global iostream objects.

## Important APIs/Data Structures
- `ios_base::Init::Init()` and `~Init()`
- `ios_base::sync_with_stdio(bool)`
- Hidden globals from `__gnu_internal`: synchronized and unsynchronized `stdio_*filebuf` storage
- Global stream objects `cin`, `cout`, `cerr`, `clog` and wide-character counterparts
- Atomic refcount `_S_refcount` and state flag `_S_synced_with_stdio`

## Control Flow
Key flows are:
1. First `ios_base::Init` construction atomically detects first-use and placement-news synchronized filebufs plus the standard stream objects.
2. It ties `cin` to `cout`, enables `unitbuf` on `cerr`, and sets wide equivalents when enabled.
3. Destruction decrements the refcount and flushes standard output streams only on the final matching transition.
4. `sync_with_stdio(false)` lazily ensures streams exist, destroys synchronized buffers in place, constructs unsynchronized `stdio_filebuf` objects, and swaps streambufs without reconstructing the streams.

## Dependencies
- `<ios>`, `<ostream>`, `<istream>`, `<fstream>`
- `<ext/stdio_filebuf.h>`, `<ext/stdio_sync_filebuf.h>`
- Hidden storage supplied by `globals_io.cc`
- Atomic helpers in `__gnu_cxx`

## Integration Points
- This is the operational counterpart to `globals_io.cc`.
- Every program using the standard iostream globals depends on this initialization path.
- Symbol alias `ios_base_library_init` exposes the constructor entry point for GNU symbol-versioned environments.

## Risks
- Highly sensitive to initialization order, placement-new correctness, and refcount races.
- `sync_with_stdio(false)` only handles the transition from synchronized to unsynchronized in this file.
- Exceptions during flush are swallowed during teardown by design.

## Test/Build Signals
- Uses synchronization annotations and atomic dispatch helpers for race-detector friendliness.
- Good validation targets are startup initialization, repeated `ios_base::Init` objects, `sync_with_stdio(false)`, and teardown flushing behavior.
