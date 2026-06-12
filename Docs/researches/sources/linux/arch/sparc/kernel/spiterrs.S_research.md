# Research: sources/linux/arch/sparc/kernel/spiterrs.S

## Purpose
This assembly file implements low-level UltraSPARC Spitfire-family trap handlers for access errors, correctable ECC errors, and MMU instruction/data access exceptions. Its job is to capture hardware fault state atomically, clear sticky hardware bits to prevent recursive traps, transition into the generic trap path, and invoke C logging/handling routines.

## Important APIs/data structures
- Entry points: `__spitfire_access_error`, `__spitfire_cee_trap`, `__spitfire_data_access_exception_tl1`, `__spitfire_data_access_exception`, `__spitfire_insn_access_exception_tl1`, `__spitfire_insn_access_exception`.
- Hardware state interfaces: `ASI_AFSR`, `ASI_AFAR`, `ASI_ESTATE_ERROR_EN`, `ASI_UDBH_ERROR_R`, `ASI_UDBL_ERROR_R`, `ASI_UDB_ERROR_W`, DMMU/IMMU `TLB_SFSR`, `DMMU_SFAR`.
- Trap-transition helpers: `etrap`, `etrap_irq`, `etraptl1`, `rtrap`, and `winfix_dax`.
- C handlers called after state capture: `spitfire_access_error`, `spitfire_data_access_exception[_tl1]`, `spitfire_insn_access_exception[_tl1]`.

## Control flow
- `__spitfire_access_error` disables ESTATE error reporting first, reads AFSR/AFAR and trap metadata, captures UDB high/low error state, clears sticky bits, then enters either the TL1 or IRQ trap wrapper before calling `spitfire_access_error`.
- `__spitfire_cee_trap` handles correctable ECC events specially: if AFSR indicates an uncorrectable error it immediately escalates to `__spitfire_access_error`; otherwise it masks only CE reporting and branches into the shared continuation path.
- Data/instruction access exception handlers read MMU fault status registers, clear `FaultValid`, recognize spill/fill trap windows where applicable, then hand off to the corresponding C helper through `etrap` or `etraptl1`.
- TL1 variants preserve and relay more privileged-state context, while non-TL1 variants use the normal trap return path after C handling.

## Dependencies
- SPARC64 trap-enter/return assembly framework and macros.
- Hardware register definitions from included assembler headers elsewhere in the architecture build.
- C handlers in the SPARC64 trap/error subsystem.

## Integration points
- Bound into the processor-specific trap table for Spitfire-class CPUs.
- Supplies raw hardware fault data to C code that can log, decode, and potentially panic or signal based on error type.
- Interacts with window-fixup paths for traps that arrive during register-window spill/fill activity.

## Risks
- This code executes in extremely constrained fault contexts; any mistake can recurse into RED state or lose the original hardware error.
- Correct sequencing of register reads and sticky-bit clears is hardware-specific and fragile.
- TL1/non-TL1 branching must be exact because the wrong trap wrapper would corrupt register state or return path.

## Test/build signals
- Build signal is successful assembly and linkage into the SPARC64 trap table.
- Runtime validation is mostly hardware-driven: correctable error logging, access exception reporting, and absence of recursive trap storms are the practical indicators.
- Diagnostic output is surfaced through the C handlers this file invokes rather than through direct printk usage here.
