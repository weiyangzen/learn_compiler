# Research: sources/gcc/libstdc++-v3/src/c++98/globals_io.cc

## Purpose
This file provides storage for the standard iostream objects and their backing buffers in a form that does not rely on fragile static initialization order. It uses aligned character arrays as placement-new targets for `cin`, `cout`, `cerr`, `clog`, and the corresponding buffer objects.

## Important APIs/Data Structures
- Fake storage typedefs such as `fake_istream`, `fake_ostream`, `fake_stdiobuf`, and `fake_filebuf`.
- Global stream object storage: `cin`, `cout`, `cerr`, `clog`, and wide-character variants.
- Hidden buffer storage in `__gnu_internal`: `buf_cout_sync`, `buf_cin_sync`, `buf_cerr_sync`, plus unsynchronized `stdio_filebuf` storage.
- Optional `ios_base::Init __ioinit` with `init_priority(90)`.

## Control Flow
There is effectively no runtime logic beyond static object definition. The operational flow is:
1. Reserve correctly sized and aligned storage for stream objects and buffers.
2. Optionally create a static `ios_base::Init` object early if init priorities are supported.
3. Leave actual construction to `ios_init.cc`, which placement-news real objects into this storage.

## Dependencies
- `bits/c++config.h`
- `<fstream>`, `<istream>`, `<ostream>`
- `<ext/stdio_filebuf.h>` and `<ext/stdio_sync_filebuf.h>`

## Integration Points
- Paired directly with `ios_init.cc`, which treats these arrays as backing storage.
- Supplies exported `std` stream object symbols and hidden `__gnu_internal` buffer storage used by `sync_with_stdio`.

## Risks
- The design depends on exact `sizeof` and alignment assumptions matching the real object types.
- Any mismatch between storage definitions here and placement-new usage elsewhere would be catastrophic.
- Initialization-order sensitivity is the whole reason this file exists, so toolchain/platform differences remain a concern.

## Test/Build Signals
- `init_priority` use is guarded by `_GLIBCXX_USE_INIT_PRIORITY_ATTRIBUTE`.
- Main validation is successful startup/link behavior for global iostream objects, especially on platforms with problematic library initialization order.
