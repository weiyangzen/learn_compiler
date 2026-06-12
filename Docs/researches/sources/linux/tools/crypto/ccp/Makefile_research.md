# Research: sources/linux/tools/crypto/ccp/Makefile

## Purpose
This Makefile builds `dbc_library.so`, a small shared library wrapping AMD PSP Dynamic Boost Control ioctls for the Python DBC tools.

## Important APIs/Data Structures
Key variables are `CFLAGS`, `LDFLAGS`, and `TARGET`. `CFLAGS` adds exported UAPI include paths and `-D__EXPORTED_HEADERS__`.

## Control Flow
The default `all` target builds `dbc_library.so` from `dbc.c` with `$(CC) -shared`, then removes executable permission from the shared object. `clean` removes the target.

## Dependencies
It depends on a C compiler and kernel UAPI headers under `include/uapi` and `include`.

## Integration Points
`dbc.py` loads `./dbc_library.so` with ctypes, so this Makefile provides the native bridge for the Python CLI and tests.

## Risks
The Python wrapper expects the shared object in the current working directory. ABI changes in `linux/psp-dbc.h` require rebuilding. The compile command does not explicitly add `-fPIC`, relying on toolchain defaults or permissiveness.

## Test/Build Signals
`make -C tools/crypto/ccp` should produce `dbc_library.so`. Python import of `dbc.py` is the next integration signal.
