# Research: sources/libunwind/src/loongarch64/Gglobal.c

## Purpose
- This file exists to perform target-dependent global initialization, including locking, MI init, DWARF init, and local address-space setup.
- Within the listed subset, it is one of the concrete translation units that bind libunwind’s generic cursor/DWARF machinery to a specific architecture, OS backend, or support subsystem.

## Important APIs/Data Structures
- Function surface: `tdep_init`.
- Direct includes: `"unwind_i.h"`, `"dwarf_i.h"`.

## Control Flow
- `tdep_init` coordinates `sigfillset`, `lock_acquire`, `mi_init`, `dwarf_init`, `tdep_init_mem_validate` and uses if x1, goto x1.

## Dependencies
- Compile-time dependencies come from `"unwind_i.h"`, `"dwarf_i.h"`.
- Runtime helper dependencies visible in this file include `sigfillset`, `lock_acquire`, `mi_init`, `dwarf_init`, `tdep_init_mem_validate`, `loongarch64_local_addr_space_init`, `lock_release`.

## Integration Points
- Public or externally reachable entry points in this file: `tdep_init`.
- The file plugs into libunwind’s DWARF engine, either by seeding cursor state, delegating stepping, or translating DWARF metadata into public APIs.

## Risks
- Shared global or cache state is synchronized manually; races here would affect all unwind clients in-process.

## Test/Build Signals
- Build signal: the file is exercised mainly by successful compilation and linkage of the relevant backend or OS-specific libunwind variant.
- Compile-time behavior changes under `UNW_REMOTE_ONLY`/`UNW_LOCAL_ONLY`, so both mode combinations matter when validating this path.

