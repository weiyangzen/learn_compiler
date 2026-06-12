# Research: sources/libunwind/src/aarch64/Ginit_local.c

## Purpose
This file implements local cursor initialization for AArch64 and is the public entry point that turns a captured context into a ready-to-step libunwind cursor.

## Important APIs/Data Structures
- `unw_init_local()` is the public initializer.
- `unw_init_local2()` is also present when the port supports explicit `use_prev_instr` control.
- `unw_init_local_common()` centralizes zeroing, cursor wiring, and the call into `common_init()` from `init.h`.

## Control Flow
Remote-only builds short-circuit with `-UNW_EINVAL`. Otherwise the common helper clears the cursor, points it at the local address space and supplied context, arranges any validation flags, and calls `common_init()` to populate register locations and initial IP/CFA state. Thin public wrappers then select default or explicit `use_prev_instr` behavior.

## Dependencies
- Depends on `unwind_i.h` for cursor fields and on `init.h` for the shared register-location setup logic.
- Depends on `tdep_init()` having prepared process-global architecture state.
- Direct includes in the file: `"unwind_i.h"`, `"init.h"`.
- Locally defined functions or helpers include: `files`, `unw_init_local_common`, `unw_init_local`, `unw_init_local2`.

## Integration Points
- This is the front door for almost every local unwind operation, including `unw_step()`, `unw_get_proc_info()`, and `tdep_trace()`.
- The file belongs to the AArch64 source sets that `src/CMakeLists.txt` and `src/Makefile.am` enumerate for both the common `libunwind.la` build and the arch-specific `libunwind-aarch64.la` variant.

## Risks
- Incorrect `use_prev_instr` defaults can shift frame attribution by one instruction and make debugging output confusing.
- Because the function writes the initial cursor state, even minor zeroing or accessor mistakes will cascade into all later APIs.
- The listed source is 80 lines long, so review effort should be scaled to a relatively moderate implementation surface.

## Test/Build Signals
The file belongs to the AArch64 source sets that `src/CMakeLists.txt` and `src/Makefile.am` enumerate for both the common `libunwind.la` build and the arch-specific `libunwind-aarch64.la` variant. The main signal here is that local unwinding and fast-trace paths start from this initializer; there is no file-local test harness.
