# Research: sources/llvm-project/lld/test/COFF/Inputs/map.yaml

## Purpose
Simple AMD64 object designed for map-file tests. It references two external exports and defines absolute/static symbols so map output can distinguish symbol classes.

## Important APIs/Data Structures
Defines `.text` with two `IMAGE_REL_AMD64_ADDR32NB` relocations to `exportfn1` and `exportfn2`, external `main`, undefined externals, absolute symbol `absolute` with value `0x42`, and static defined symbol `staticdef` with value `0x43`.

## Control Flow
lld resolves the externals, lays out `.text`, and emits map output that can include public, static, undefined/imported, and absolute symbols with predictable values.

## Dependencies
Depends on AMD64 relocations, map-file generation, and symbol classification in lld COFF.

## Integration Points
Used by tests invoking `/map` or equivalent map output inspection.

## Risks
Changing absolute/static values or names invalidates exact map checks. The relocation offsets must match the eight bytes of section data.

## Test/Build Signals
Expected signals are map entries for `main`, resolved exports, `absolute`, and `staticdef` with deterministic addresses or classifications.

