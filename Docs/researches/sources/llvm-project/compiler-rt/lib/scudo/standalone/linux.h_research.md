# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/linux.h

## Purpose
`linux.h` supplies the Linux-specific `MapPlatformData` type required by the generic platform mapping API.

## Important APIs/data structures
Under `SCUDO_LINUX`, it defines `struct MapPlatformData {}` as an empty placeholder because Linux mapping calls do not need persistent platform metadata.

## Control flow
There is no runtime flow. The type exists so `common.h` can expose a uniform `MapPlatformData *` parameter across platforms.

## Dependencies
It includes `platform.h` and is gated by `SCUDO_LINUX`.

## Integration points
`common.h`, `mem_map.h`, `linux.cpp`, and `mem_map_linux.cpp` all rely on this platform type existing. Generic code can pass `nullptr` or an address to a zero-sized metadata object without special-casing Linux.

## Risks
The empty type signals that Linux mapping ownership is tracked only by addresses and sizes. Code must not assume `MapPlatformData` contains portable fields.

## Test/build signals
Linux builds validate that generic mapping declarations compile. Cross-platform builds catch accidental field accesses that would not exist on Linux.
