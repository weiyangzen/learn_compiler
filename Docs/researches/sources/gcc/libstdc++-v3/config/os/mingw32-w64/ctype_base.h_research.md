# Research: sources/gcc/libstdc++-v3/config/os/mingw32-w64/ctype_base.h

## Purpose
Defines the libstdc++ synthetic `ctype_base` mask layout for MinGW-w64 because CRT-native ctype masks do not satisfy C++ locale requirements.

## Important APIs/Data Structures
- `mask` is `unsigned short`, with synthetic bit positions for all standard narrow-character categories.

## Control Flow
- Compile-time only.

## Dependencies
- Depends on libstdc++ locale code rather than CRT ctype masks.

## Integration Points
- Used by the explicit classic-table generator in the matching configure file.

## Risks
- Synthetic masks require the classic table and inline classifier to stay perfectly synchronized.

## Test/Build Signals
- Classification tests should verify C++ expectations rather than CRT-native behavior.
