# Research: sources/linux/arch/arm/mm/pabort-v7.S

## Purpose
Implements the ARMv7 prefetch-abort entry stub, capturing both fault address and fault status before handing off to the shared handler.

## Important APIs/Data Structures
- `v7_pabort`: ARMv7 abort entry point.
- CP15 `IFAR` read into `r0` and `IFSR` read into `r1`.
- `do_PrefetchAbort`: common downstream handler.

## Control Flow
- Reads the instruction fault address register with `mrc p15, 0, r0, c6, c0, 2`.
- Reads the instruction fault status register with `mrc p15, 0, r1, c5, c0, 1`.
- Branches to `do_PrefetchAbort`; `r2`, `r4-r11`, and `r13` are preserved by contract.

## Dependencies
- ARMv7 CP15 fault registers and shared linkage/assembler macros.
- The common prefetch-abort handling stack in the arch/arm fault path.

## Integration Points
- Used by ARMv7 processor support that wants full IFAR/IFSR information.
- Depends on vector placement and exception entry code configured elsewhere in arch/arm/mm.

## Risks
- Any mismatch between what `do_PrefetchAbort` expects in `r0/r1` and what this stub populates would break fault decoding.
- Only instruction-side fault metadata is captured; mixed instruction/data failure diagnosis still depends on higher-level context.

## Test/Build Signals
- Build signal is simple symbol assembly.
- Runtime signal is accurate IFAR/IFSR reporting during ARMv7 instruction faults.
