# Research: sources/linux/crypto/cast_common.c

## Purpose
Supplies the four shared CAST lookup tables used by both CAST5 and CAST6 implementations, centralizing large constant data to avoid duplication.

## Important APIs/Data Structures
- Exported visible arrays `cast_s1`, `cast_s2`, `cast_s3`, `cast_s4`.

## Control Flow
There is no runtime control flow beyond module load/unload metadata. The file’s job is to place the constant S-box arrays in a separate translation unit and export them to other crypto modules.

## Dependencies
- `crypto/cast_common.h` for declarations.
- Module/export infrastructure.

## Integration Points
- `cast5_generic.c` and `cast6_generic.c` bind these arrays through preprocessor aliases and use them inside their round functions.

## Risks
- Any corruption or accidental edit to a table element breaks both CAST implementations.
- Because the file is pure data, review burden is mostly about provenance and immutability rather than algorithm flow.

## Test/Build Signals
- Successful symbol export is the practical build signal.
- No tests or runtime registration logic are present.
