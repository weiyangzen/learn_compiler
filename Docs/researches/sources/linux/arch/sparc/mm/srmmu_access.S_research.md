# Research: sources/linux/arch/sparc/mm/srmmu_access.S

## Purpose
Provides tiny SRMMU register accessors in assembly so the kernel can patch LEON-specific versus Sun-specific MMU ASI sequences at runtime.

## Important APIs/Data Structures
- Exported entry points: `srmmu_get_mmureg()`, `srmmu_set_mmureg()`, `srmmu_set_ctable_ptr()`, `srmmu_set_context()`, `srmmu_get_context()`, `srmmu_get_fstatus()`, and `srmmu_get_faddr()`.
- Uses the `LEON_PI` and `SUN_PI_` patch macros together with SRMMU register offsets such as `SRMMU_CTX_REG` and `SRMMU_FAULT_STATUS`.

## Control Flow
- Each leaf routine selects the correct ASI sequence through the patch macros, performs a single load or store against the MMU register bank, and returns immediately.
- `srmmu_set_ctable_ptr()` additionally shifts and masks the physical address into SRMMU context-table format before writing it.

## Dependencies
- Depends on `asm/asmmacro.h`, `asm/pgtsrmmu.h`, and `asm/asi.h` for register encodings and runtime-patching glue.

## Integration Points
- Called from `srmmu.c` during MMU probing, paging initialization, context switches, and fault-status inspection.

## Risks
- These routines are tiny but sit on the MMU control path; an incorrect ASI, register number, or shift would corrupt global MMU state immediately.
- Their contract relies on the patching infrastructure remaining instruction-layout compatible.

## Test/Build Signals
- Build success requires the patch macros to assemble on all supported SRMMU targets.
- Runtime signal is simple: MMU type probing and context-table programming must work before higher-level MM code can proceed.
