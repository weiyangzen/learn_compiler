# Research: sources/linux/include/linux/kasan-tags.h

## Purpose
`kasan-tags.h` defines tag constants shared by KASAN tag-based modes.

## Important APIs and Data Structures
Constants include `KASAN_TAG_KERNEL` for native kernel pointers, `KASAN_TAG_INVALID` for inaccessible memory, `KASAN_TAG_MAX` for random tags, and `KASAN_TAG_MIN`, which is `0xF0` for hardware tags and `0x00` otherwise.

## Control Flow
Only preprocessor selection is present. `CONFIG_KASAN_HW_TAGS` changes the minimum random tag range.

## Dependencies
The header depends only on KASAN configuration macros.

## Integration Points
KASAN allocation, poisoning, tag reset, and reporting code use these values to choose valid allocation tags and mark invalid memory.

## Risks
Changing tag values affects ABI-like expectations between allocator instrumentation, architecture tag manipulation, and reports. Random tag ranges differ between hardware and software modes.

## Test/Build Signals
Build signals include hardware-tag and non-hardware-tag configurations. Runtime signals include valid tag assignment, invalid tag poisoning, and correct report classification.
