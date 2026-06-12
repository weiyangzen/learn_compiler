# Research: sources/linux/drivers/gpu/drm/xe/regs/xe_oa_regs.h

## Purpose
This header defines OA/OAR/OAG/OAM/OAMERT performance observation registers, buffers, control bits, status bits, trigger registers, and media-base adjustments.

## Important APIs/Data Structures
Key macros include `RPM_CONFIG1`, `EU_PERF_CNTL*`, `OAR_OACONTROL`, `OAG_OAGLBCTXCTRL`, `OAG_OAHEADPTR`, `OAG_OATAILPTR`, `OAG_OABUFFER`, `OAG_OACONTROL`, `OAG_OA_DEBUG`, `OAG_OASTATUS`, OAM offset helpers like `OAM_CONTROL(base)`, media base constants `XE_OAM_*`, and `OAMERT_*` registers. It defines used-bit masks for validating control writes.

## Control Flow
There are no functions. OA code programs counters, buffer pointers, context controls, debug options, and MMIO triggers using the register macros and decodes status bits for overflow or lost reports.

## Dependencies
It includes `regs/xe_gt_regs.h`, which supplies media GT offset constants, and relies on `XE_REG` and bit helpers through that include chain.

## Integration Points
The file integrates with performance monitoring, OA stream setup, context-switch report control, media OA units, and MERT OA paths.

## Risks
OA controls affect performance collection correctness and can lose reports if head/tail, buffer size, or status handling is wrong. The mixed OAG, OAR, OAM, and OAMERT register families make platform/unit selection a key risk.

## Test/Build Signals
Build coverage comes from OA/perf code. Runtime signals include successful OA stream creation, no buffer overflows under expected load, and correct status reporting for lost reports or counter overflow.
