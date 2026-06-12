# Research: sources/linux/arch/powerpc/xmon/spr_access.S

## Purpose
This assembly file gives xmon a generic way to read or write arbitrary PowerPC special-purpose registers by SPR number, without needing one helper function per register.

## Important APIs/data structures
It exports `xmon_mfspr(sprn, default_value)` and `xmon_mtspr(sprn, new_value)`. Both branch into `xmon_mxspr`, which computes an index into one of two 1024-entry branch tables: `.Lmfspr_table` or `.Lmtspr_table`.

## Control flow
`xmon_mfspr` and `xmon_mtspr` load the correct table base into `r5` and branch to `xmon_mxspr`. `xmon_mxspr` masks the SPR number to 10 bits, multiplies by 8 with `rlwinm`, adds the offset to the table base, moves the target into CTR, and `bctr`s into the generated `mfspr` or `mtspr` stub. For reads, `r3` is preloaded with the default value so fault handlers can leave a defined return value behind.

## Dependencies
It depends on PowerPC assembly support headers `ppc_asm.h` and `asm-compat.h`, plus the architecture’s `mfspr`/`mtspr` instruction encoding rules.

## Integration points
`xmon.c` wraps these entry points in `read_spr()` and `write_spr()`, surrounding them with fault recovery. That makes SPR inspection and modification available from xmon commands while keeping machine checks localized.

## Risks
The dispatch table covers all 1024 SPR slots whether or not the current CPU implements them. Correctness therefore depends on xmon’s surrounding fault handling. Any ABI mismatch in register usage would break all SPR access paths at once.

## Test/build signals
Successful assembly and linking into xmon are the first signals. Runtime validation is reading known SPRs, writing safe test registers where supported, and confirming unsupported SPR numbers fault cleanly rather than crashing the monitor.
