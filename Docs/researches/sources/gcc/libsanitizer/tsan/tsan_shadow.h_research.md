# Research: sources/gcc/libsanitizer/tsan/tsan_shadow.h

## Purpose
Defines the compact 4-byte shadow-cell format used by ThreadSanitizer to record the last access metadata for a memory slot. It is one of the key performance-critical contracts in the runtime.

## Important APIs/Data Structures
- Key types: `FastState`, `Parts`, `Shadow`.
- Key APIs/symbols: `FastState`, `Reset`, `SetSid`, `sid`, `epoch`, `SetEpoch`, `SetIgnoreBit`, `ClearIgnoreBit`, `GetIgnoreBit`, `Shadow`, `raw`, `access`, and 7 more.
- Key macros/constants: `TSAN_SHADOW_H`.

## Control Flow
The header provides inline encoding and decoding helpers: `FastState` tracks thread slot and epoch, while `Shadow` overlays access size, offset, read/write, atomic, and free markers onto the same raw word. `LoadShadow` and `StoreShadow` use relaxed atomics because the algorithm reasons about epochs rather than C++ memory ordering on the metadata itself.

## Dependencies
Visible source dependencies: `"tsan_defs.h"`. Important compile/runtime gates: `TSAN_SHADOW_H`.

## Integration Points
Everything that touches shadow memory depends on this layout, especially access instrumentation, race reporting, and synchronization tracking. The free markers and rodata marker are also part of the contract with allocator and platform mapping code.

## Risks
Bitfield packing, endianness branches, and the overlap between ignore and atomic bits make this header fragile. A silent layout mismatch would not fail loudly at compile time; it would corrupt race classification and make reports nonsensical.

## Test/Build Signals
The `static_assert` size checks are the direct build-time guard. Runtime signals are race tests around reads, atomics, and frees, because those are the paths most sensitive to mis-encoded access metadata.
