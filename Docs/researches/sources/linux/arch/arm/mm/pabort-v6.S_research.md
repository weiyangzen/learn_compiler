# Research: sources/linux/arch/arm/mm/pabort-v6.S

## Purpose
Provides the ARMv6 prefetch-abort entry stub, adding fault-status register capture before delegating to the shared abort handler.

## Important APIs/Data Structures
- `v6_pabort`: ARMv6-specific abort entry point.
- CP15 `IFSR` read via `mrc p15, 0, r1, c5, c0, 1`.
- `do_PrefetchAbort`: common abort processing target.

## Control Flow
- Receives the same vector-entry register contract as the legacy stub.
- Copies the aborted PC from `r4` into `r0`.
- Reads the instruction fault status register into `r1`.
- Branches to `do_PrefetchAbort` with richer fault metadata than the legacy path.

## Dependencies
- ARM CP15 instruction-fault status register availability on v6-class cores.
- Shared linkage/assembler macros and the common abort handler.

## Integration Points
- Used by the generic ARMv6 processor shell in `proc-v6.S` through `pabort=v6_pabort`.
- Pairs with early vector setup from ARM MM initialization.

## Risks
- It does not capture an instruction fault address register; consumers rely on the PC and status only.
- The stub is tiny, so any future change in abort ABI must be propagated here explicitly.

## Test/Build Signals
- Build-time signal is straightforward assembly success and symbol resolution.
- Runtime signal is correct fault-status reporting on ARMv6 prefetch aborts.
