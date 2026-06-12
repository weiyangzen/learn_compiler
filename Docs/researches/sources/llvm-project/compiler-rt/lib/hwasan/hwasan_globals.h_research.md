# Research: sources/llvm-project/compiler-rt/lib/hwasan/hwasan_globals.h

## Purpose
This header defines the HWASan global descriptor view and declares the function for finding descriptors in an ELF object.

## Important APIs/Data Structures
`hwasan_global` stores `gv_relptr` and `info`. Its methods expose `size()` from the low 24 bits of `info`, `addr()` via descriptor-relative addressing, and `tag()` from the upper bits. `HwasanGlobalsFor` returns an `ArrayRef<const hwasan_global>`.

## Control Flow
The header has no direct control flow. The descriptor methods perform lightweight decoding of compiler-emitted metadata.

## Dependencies
It depends on `<link.h>` for ELF program-header types and sanitizer common, internal definitions, and `ArrayRef`.

## Integration Points
The runtime uses this header for global poisoning during initialization and module-load hooks. Reporting also uses descriptors as fallback global-size metadata when debug symbols are unavailable.

## Risks
The descriptor is intended to be overlaid on PT_NOTE bytes, not constructed normally. The packed bit interpretation of `info` and relative addressing must match compiler output exactly.

## Test/Build Signals
Global-tagging tests, DSO tests, and report diagnostics for globals indirectly validate the descriptor ABI. Build success validates ELF support.
