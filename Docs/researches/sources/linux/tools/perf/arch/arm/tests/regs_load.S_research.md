# Research: sources/linux/tools/perf/arch/arm/tests/regs_load.S

## Purpose
Implements ARM assembly helper `perf_regs_load()` for perf's DWARF unwind tests.

## Important APIs/Data Structures
- Defines byte offsets for ARM registers in a `u64` register array.
- `SYM_FUNC_START(perf_regs_load)` stores r0-r9, sl, fp, ip, sp, lr, and pc-equivalent values.

## Control Flow
The function receives the output buffer in `r0`, stores current register values at fixed 8-byte-stride offsets, stores `lr` as both LR and PC so unwinding skips the helper call, then returns via `mov pc, lr`.

## Dependencies
Includes `linux/linkage.h` for symbol macros and must match constants from ARM perf UAPI register numbering.

## Integration Points
Called by `dwarf-unwind.c` to seed a synthetic sample's user registers.

## Risks
Because `r0` is both argument and stored register, the saved r0 value is the buffer pointer, which is expected for this test context. Offset/register ordering must match `PERF_REG_ARM_*` values.

## Test/Build Signals
Assembly must compile for ARM. DWARF unwind test success validates that saved SP/LR/PC are usable.
