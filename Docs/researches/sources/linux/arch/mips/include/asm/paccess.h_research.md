# Research: sources/linux/arch/mips/include/asm/paccess.h

## Purpose
`paccess.h` provides protected memory-access helpers for MIPS code that may touch nonexistent or faulting physical memory/device space and needs DBE/IBE-safe probing instead of taking an unrecoverable exception.

## Important APIs/data structures
- Public macros `get_dbe(x, ptr)` and `put_dbe(x, ptr)` wrap the size-generic internals.
- `__get_dbe()` / `__put_dbe()` are statement-expression macros that choose the correct instruction width (`lb/lh/lw/ld` or `sb/sh/sw/sd`) based on operand size.
- `__get_dbe_asm()` / `__put_dbe_asm()` emit the inline assembly with `.fixup` sections and entries in `__dbe_table`.
- Exception/lookup hooks: `handle_ibe()`, `handle_dbe()`, `search_dbe_table()`, `__get_dbe_unknown()`, and `__put_dbe_unknown()`.
- `struct __large_pstruct` and `__mp(x)` are assembly helpers to force an addressable memory operand.

## Control flow
- On each protected access, the macro initializes an error register, selects the correct load/store width, and emits an instruction labeled `1`.
- If the access faults, exception handling redirects via the `__dbe_table` entry to fixup label `3`, which sets `-EFAULT`, zeros the loaded value for reads, and resumes at label `2`.
- Successful accesses leave the error code as zero.
- Unsupported access sizes route to the `*_unknown()` externs.

## Dependencies
- Includes `<linux/errno.h>` for `-EFAULT`.
- Depends on MIPS assembler/linker support for custom exception tables and the surrounding DBE handler infrastructure.

## Integration points
- Used by low-level MIPS platform code for probing memory-mapped devices or questionable addresses safely.
- Complements the external DBE handlers and exception-table lookup logic in the architecture code.

## Risks
- Macro-heavy design can obscure control flow and makes type/side-effect mistakes harder to spot.
- Only sizes 1, 2, 4, and 8 are supported.
- Correct behavior depends on architecture exception routing and linker-section handling; if those are broken, the fallback safety disappears.

## Test/build signals
- Build correctness requires assembler support for the emitted sections and relocation forms (`.word` vs `.dword`).
- Runtime validation normally comes from fault-injection or device-probe paths; none was executed here.
