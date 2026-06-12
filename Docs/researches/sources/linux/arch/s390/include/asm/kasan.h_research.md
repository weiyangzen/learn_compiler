# Research: sources/linux/arch/s390/include/asm/kasan.h

## Purpose
Publishes the s390 KASAN shadow-memory geometry.

## Important APIs/data structures
Defines `KASAN_SHADOW_SCALE_SHIFT`, `KASAN_SHADOW_SIZE`, `KASAN_SHADOW_OFFSET`, `KASAN_SHADOW_START`, and `KASAN_SHADOW_END` when `CONFIG_KASAN` is enabled.

## Control flow
There is no runtime logic. The macros compute the fixed shadow mapping region from the top-level region-table geometry and the configured shadow offset.

## Dependencies
Depends on `_REGION1_SHIFT` from the page-table geometry and on `CONFIG_KASAN`.

## Integration points
Consumed by KASAN mapping/setup code and any arch logic that must reason about the shadow address range.

## Risks
These constants must match the real page-table layout and linker/memory-map decisions. A wrong shadow range would make KASAN unusable or cause shadow accesses to overlap normal kernel memory.

## Test/build signals
Signals are successful KASAN builds and boot on s390, plus correct sanitizer reporting without early shadow faults.
