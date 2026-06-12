# Research: sources/linux/tools/perf/arch/arm64/include/perf_regs.h

## Purpose
Defines ARM64 perf register capture constants and the `perf_regs_load()` prototype for architecture tests.

## Important APIs/Data Structures
- Temporarily aliases `perf_event_arm_regs` to `perf_event_arm64_regs` before including ARM64 UAPI perf registers.
- Declares `void perf_regs_load(u64 *regs);`.
- Defines `PERF_REGS_MASK`, `PERF_REGS_MAX`, and 64-bit `PERF_SAMPLE_REGS_ABI`.

## Control Flow
The header supplies constants and prototypes used by ARM64 test code to allocate, fill, and describe synthetic sample registers.

## Dependencies
Depends on Linux types and `arch/arm64/include/uapi/asm/perf_regs.h`.

## Integration Points
Used by ARM64 DWARF unwind test code and `regs_load.S`.

## Risks
Mask calculation assumes `PERF_REG_ARM64_MAX` remains within 64-bit shift range. The temporary macro alias must not leak, and is explicitly undefined after include.

## Test/Build Signals
ARM64 DWARF unwind tests should build and mark samples with `PERF_SAMPLE_REGS_ABI_64`.
