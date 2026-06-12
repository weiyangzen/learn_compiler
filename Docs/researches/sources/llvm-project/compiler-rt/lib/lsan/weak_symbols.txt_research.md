# Research: sources/llvm-project/compiler-rt/lib/lsan/weak_symbols.txt

## Purpose
Lists weak interface symbols expected by the LSan runtime symbol/export machinery. It is a small data file used during runtime linkage rather than C++ compilation.

## Important APIs/Data Structures
The important entries are weak LSan hook symbols such as default options, default suppressions, and the runtime-off switch when weak hooks are supported by the target configuration.

## Control Flow
There is no runtime control flow in this file. Build scripts consume the list to influence symbol visibility or weak-symbol checks for the LSan runtime.

## Dependencies
Depends on the surrounding compiler-rt build system and symbol-list tooling. The symbols correspond to declarations and weak definitions in `lsan_common.h` and `lsan_common.cpp`.

## Integration Points
Integrates with user-provided weak hooks that let programs customize LSan options, suppressions, or disable detection without requiring strong linkage against every hook.

## Risks
Risks are export-list drift and platform weak-symbol behavior differences. Missing an expected weak symbol can break user customization; exporting too much can expose private runtime internals.

## Test/Build Signals
Build signals are sanitizer runtime symbol-generation steps that read this file. Tests should link binaries with and without user-provided weak hooks and verify runtime option/suppression discovery.

