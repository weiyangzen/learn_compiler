# Research: sources/libunwind/src/loongarch64/Gresume.c

## Purpose
- This file exists to resume execution from an unwind cursor by restoring machine state or delegating to the address-space resume hook.
- Within the listed subset, it is one of the concrete translation units that bind libunwind’s generic cursor/DWARF machinery to a specific architecture, OS backend, or support subsystem.

## Important APIs/Data Structures
- Function surface: `loongarch64_local_resume`, `establish_machine_state`, `unw_resume`.
- Important data structures/types mentioned here: `struct cursor`, `struct sigcontext`, `unw_addr_space_t`, `unw_cursor_t`, `unw_tdep_context_t`, `unw_word_t`.
- Direct includes: `<stdlib.h>`, `"unwind_i.h"`.

## Control Flow
- `loongarch64_local_resume` coordinates `volatile`, `unreachable`, `Debug` and uses if x1, for x1.
- `establish_machine_state` coordinates `Debug`, `unw_regname`, `tdep_access_reg`, `access_reg` and uses if x1, for x1.
- `unw_resume` coordinates `Debug`, `establish_machine_state` and uses if x1.
- In-file maintenance notes: `FIXME for LoongArch64.`.

## Dependencies
- Compile-time dependencies come from `<stdlib.h>`, `"unwind_i.h"`.
- Runtime helper dependencies visible in this file include `volatile`, `unreachable`, `Debug`, `unw_regname`, `tdep_access_reg`, `access_reg`, `establish_machine_state`.

## Integration Points
- Public or externally reachable entry points in this file: `loongarch64_local_resume`, `establish_machine_state`, `unw_resume`.
- The file plugs into libunwind’s DWARF engine, either by seeding cursor state, delegating stepping, or translating DWARF metadata into public APIs.
- It also participates in address-space integration, so accessor tables and caching policy directly affect the behavior seen here.

## Risks
- The source carries an explicit maintenance warning: `FIXME for LoongArch64.`.
- Some paths intentionally reject the operation with `-UNW_EINVAL`, so callers must tolerate incomplete backend support.
- Correctness depends on hard-coded ABI and OS layout assumptions; kernel or libc layout drift would break unwinding or context restore.

## Test/Build Signals
- Build signal: the file is exercised mainly by successful compilation and linkage of the relevant backend or OS-specific libunwind variant.
- Compile-time behavior changes under `UNW_REMOTE_ONLY`/`UNW_LOCAL_ONLY`, so both mode combinations matter when validating this path.
- Runtime signal: debug logging hooks are present, which helps validate control flow in instrumented builds.
- Negative signal: comments indicate intentionally incomplete coverage, so a clean build does not imply fully implemented runtime behavior.

