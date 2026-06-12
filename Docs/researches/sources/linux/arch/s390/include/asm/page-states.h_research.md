# Research: sources/linux/arch/s390/include/asm/page-states.h

## Purpose
Implements s390 page-state transitions through the ESSA instruction, primarily for CMMA-backed page aging/state tracking.

## Important APIs/data structures
Important macros are `ESSA_GET_STATE`, `ESSA_SET_UNUSED`, `ESSA_SET_STABLE`, and related command IDs. Core helpers are `essa()`, `__set_page_state()`, `__set_page_unused()`, `__set_page_stable_dat()`, `__set_page_stable_nodat()`, `__arch_set_page_nodat()`, and `__arch_set_page_dat()`. Global `cmma_flag` controls whether the feature is active and which stable-state variant is used.

## Control flow
The helpers iterate page-by-page, translate the virtual address to a physical page-aligned address, and issue the ESSA instruction with the requested command. The exported arch helpers first check `cmma_flag` to skip all work when CMMA is unavailable.

## Dependencies
Depends on `asm/page.h` for address and page-size helpers and on architecture support for the ESSA instruction.

## Integration points
Used by MM code that wants to communicate page-state transitions to hardware/firmware for memory-management or virtualization-related accounting.

## Risks
Because the code directly emits ESSA instructions per page, incorrect physical address calculation or wrong command selection can corrupt memory-state accounting. The `cmma_flag` branching also means behavior changes materially across hardware/configuration states.

## Test/build signals
Signals come from CMMA-enabled systems where page-state operations behave as expected and do not fault. Non-CMMA systems should safely no-op through the exported wrappers.
