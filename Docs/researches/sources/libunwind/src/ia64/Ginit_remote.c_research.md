# Research: sources/libunwind/src/ia64/Ginit_remote.c

## Purpose
- This file implements IA-64 `unw_init_remote()`, the cursor constructor for a non-local address space accessed through libunwind callbacks.
- It mirrors local initialization but assumes registers and memory must be fetched through the address-space accessors rather than directly from the host process.

## Important APIs/Data Structures
- The exported API is `unw_init_remote(unw_cursor_t *cursor, unw_addr_space_t as, void *as_arg)`.
- It depends on `ia64_get()` plus `IA64_REG_LOC()` to fetch the initial stack pointer from GR12 and the register backing-store pointer from AR.BSP.

## Control Flow
- In local-only builds the function returns `-UNW_EINVAL`, since remote address spaces are unavailable by definition.
- Otherwise it lazily initializes backend globals, special-cases `as == unw_local_addr_space` by delegating to `unw_init_local()`, and for real remote targets fetches `sp` and `bsp` before calling `common_init()`.

## Dependencies
- The file depends on `init.h`, `unwind_i.h`, and the correctness of the supplied accessor table inside `as`.
- It also relies on the register-location macros used by `ia64_get()` matching the target ABI and endianness selected for the address space.

## Integration Points
- Ptrace-based unwinders, core-file readers, and other remote front ends call this function after creating an IA-64 address space.
- Once initialized, the cursor flows into the same step, save-location, and proc-info machinery as a local cursor, but all state access remains callback-driven.

## Risks
- If the caller accidentally passes the local address space with a remote-style `as_arg`, the special-case delegation to `unw_init_local()` can become semantically wrong.
- Any accessor bug in the initial GR12 or AR.BSP fetch will compromise the whole cursor before later validation has a chance to detect it.

## Test/Build Signals
- The build signal is successful compilation in remote-capable configurations and correct exclusion from local-only builds.
- A runtime signal is the ability to step a remotely initialized cursor immediately after construction without first fixing obvious `sp` or `bsp` corruption.
