# Research: sources/linux/tools/perf/arch/arm64/tests/regs_load.S

## Purpose
Implements ARM64 assembly helper `perf_regs_load()` for perf's DWARF unwind tests.

## Important APIs/Data Structures
- `STR_REG(r)` and `LDR_REG(r)` macros store/load x-registers in a `u64` array by register index.
- `SP` and `PC` offsets store stack pointer and program counter slots.
- `SYM_FUNC_START/END(perf_regs_load)` expose the helper symbol.

## Control Flow
The function stores x0-x30, copies SP through x1 into the SP slot, stores x30 as PC so unwinding skips the helper call, restores x1 from the saved buffer, and returns.

## Dependencies
Includes `linux/linkage.h` and must align with ARM64 perf register numbering from UAPI headers.

## Integration Points
Called by ARM64 `dwarf-unwind.c` to seed synthetic sample register data.

## Risks
The helper mutates x1 while saving SP and restores it before return. Offset ordering must remain synchronized with `PERF_REG_ARM64_*`; otherwise unwinding uses incorrect registers.

## Test/Build Signals
Assembly must compile for ARM64. DWARF unwind test success validates saved SP/PC/LR behavior.
