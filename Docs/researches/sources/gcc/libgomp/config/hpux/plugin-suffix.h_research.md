# Research: sources/gcc/libgomp/config/hpux/plugin-suffix.h

## Purpose
This header defines the HP-UX-specific plugin soname suffix pattern.

## Important APIs/Data Structures
It exports `SONAME_SUFFIX(n)`, which expands to `".sl.<n>"`.

## Control Flow
There is no runtime logic; the macro is consumed while constructing plugin library names.

## Dependencies
It depends on the build system sharing the `SONAME_SUFFIX` abstraction across host platforms.

## Integration Points
This file is part of the portability layer for naming dynamically loaded libgomp plugin artifacts on HP-UX.

## Risks
Incorrect suffix generation would misname plugin libraries and prevent dynamic loading.

## Test/Build Signals
Signals include correctly named HP-UX plugin outputs and successful resolution of those filenames by the plugin loader.
