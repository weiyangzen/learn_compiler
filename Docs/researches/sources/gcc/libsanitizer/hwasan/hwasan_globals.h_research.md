# Research: sources/gcc/libsanitizer/hwasan/hwasan_globals.h

## Purpose
This header defines the runtime view of compiler-emitted HWASan global descriptors and declares the ELF-note parser that returns them for a loaded module.

## Important APIs/Data Structures
The central data structure is `struct hwasan_global`, with helper accessors `size()`, `addr()`, and `tag()`. The key API is `ArrayRef<const hwasan_global> HwasanGlobalsFor(...)`.

## Control Flow
The header contains no runtime flow, but it encodes how global descriptors are interpreted: `gv_relptr` is relative to the descriptor location in the note, `info` packs the tag and size, and larger globals may be represented by multiple descriptors.

## Dependencies
It depends on `<link.h>` and `sanitizer_common` array/basic definitions.

## Integration Points
The parser implementation in `hwasan_globals.cpp` returns arrays of this type, and `hwasan.cpp` uses those descriptors to tag global storage during startup and DSO load notifications.

## Risks
Descriptor layout is ABI-sensitive between compiler instrumentation and runtime parsing. Changes to `info` packing or relative-address interpretation would break global tagging.

## Test/Build Signals
The accessor methods themselves are small signals of the packed representation. Correct parsing and tagging of instrumented globals during module load is the practical end-to-end test.
