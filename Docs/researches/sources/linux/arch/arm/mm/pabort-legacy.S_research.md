# Research: sources/linux/arch/arm/mm/pabort-legacy.S

## Purpose
Implements the legacy prefetch-abort entry stub for older ARM MMU paths that do not expose modern fault-address/status registers.

## Important APIs/Data Structures
- `legacy_pabort`: assembly entry point called from the abort vector path.
- `do_PrefetchAbort`: shared C/assembly handler this stub tail-calls.

## Control Flow
- Receives `r2 = pt_regs`, `r4 = aborted PC`, and `r5 = parent PSR`.
- Moves the aborted instruction address from `r4` into `r0`.
- Loads a fixed synthetic status value `#5` into `r1`.
- Branches directly to `do_PrefetchAbort`.

## Dependencies
- ARM linkage and assembler support from `<linux/linkage.h>` and `<asm/assembler.h>`.
- The common abort handling implementation behind `do_PrefetchAbort`.

## Integration Points
- Selected by processor function tables in older processor support files using `pabort=legacy_pabort`.
- Forms part of the exception-vector handoff established by early ARM MM initialization.

## Risks
- The fixed status code carries less information than newer CPUs expose, so downstream decoding is necessarily coarse.
- Any calling-convention mismatch with vector entry code or `do_PrefetchAbort` would corrupt abort reporting immediately.

## Test/Build Signals
- Extremely small file with a single entry point; build success mainly proves symbol and calling-convention consistency.
- Runtime validation comes from correct prefetch-abort decoding on legacy cores that use this stub.
