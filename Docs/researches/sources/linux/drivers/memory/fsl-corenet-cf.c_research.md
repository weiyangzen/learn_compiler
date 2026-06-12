# Research: sources/linux/drivers/memory/fsl-corenet-cf.c

## Purpose
This platform driver reports Freescale/NXP CoreNet Coherency Fabric errors. It enables fabric error interrupts, decodes captured error registers for CCF1 and CCF2 variants, logs critical diagnostics, and disables interrupt generation on remove.

## Important APIs/Data Structures
`struct ccf_info` records the hardware version, error-register offset, and presence of the BRR register. `struct ccf_err_regs` maps the error detect, enable/disable, interrupt-enable, capture attribute, and capture address registers. `struct ccf_private` stores match data, device pointer, MMIO base, typed error register window, and the T1040 quirk flag.

## Control Flow
Probe maps the register space, resolves match data, locates the error register block, optionally reads `CCF_BRR` to detect T1040-specific error bits, requests the platform IRQ, and enables LAE/CV plus T1040 UTID/MCST events. The IRQ handler reads big-endian error and capture registers, rate-limits logs, decodes version-specific capture-valid and source-id fields, prints error categories and address/source information, then writes `errdet` back to clear handled bits.

## Dependencies
The driver uses platform resources, OF compatible data, big-endian MMIO accessors, IRQ handling, ratelimit state, and device logging. It relies on register layout definitions embedded in this file.

## Integration Points
It matches `fsl,corenet1-cf` and `fsl,corenet2-cf`. CCF1 uses `errdis` as an enable register; CCF2 uses `errdis` to disable detection and `errinten` for interrupts. The platform IRQ must be wired in device tree.

## Risks
Register semantics differ by hardware version, especially the inverted role of `errdis`. T1040 detection depends on an undocumented BRR IPID field. Logging is critical but rate-limited, so repeated errors may be collapsed. The handler clears all bits present in `errdet`, even if logging was skipped by rate limiting.

## Test/Build Signals
Build should validate OF table and module platform driver registration. Runtime signals include probe success, IRQ request success, correct enable register values for CCF1/CCF2, and diagnostic logs when fabric errors are injected or observed.
