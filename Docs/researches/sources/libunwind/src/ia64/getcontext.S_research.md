# Research: sources/libunwind/src/ia64/getcontext.S

## Purpose
- This file implements `_Uia64_getcontext`, libunwind's IA-64-specific context capture routine compatible with libc `getcontext()` semantics but namespaced for the library.
- It snapshots enough machine state into the IA-64 signal-context layout for later local unwinding or context restoration.

## Important APIs/Data Structures
- The exported entry point is `_Uia64_getcontext`.
- The file uses `ucontext_i.h` offsets such as `SC_FLAGS`, `SC_GR`, `SC_BR`, `SC_FR`, `SC_PFS`, `SC_UNAT`, `SC_FPSR`, `SC_RNAT`, and `SC_BSP`.
- It also relies on named scratch registers like `rUNAT`, `rFLAGS`, `rBSP`, and `rRNAT` defined in that header to keep the assembly readable and consistent with the restore path.

## Control Flow
- The routine allocates a minimal frame, captures preserved integer, branch, floating-point, and application registers, flushes the register stack, and saves the resulting RSE state into the target context structure.
- It temporarily forces lazy RSE mode, reconstructs the current NaT word into the saved `sc_nat` field, saves the needed high floating-point registers, restores the caller's `ar.rsc` and `ar.unat`, and returns `0` in `r8`.

## Dependencies
- The file depends on the private `ucontext_i.h` contract and on IA-64 instructions such as `flushrs`, `mov.m ar.rsc`, `st8.spill`, and `stf.spill`.
- It assumes the saved layout matches what local init, signal-frame handling, and context restore code expect elsewhere in the backend.

## Integration Points
- This routine is an upstream source of `unw_context_t` / `ucontext_t` data consumed by `unw_init_local()` and potentially by restore paths that treat saved contexts as unwindable frames.
- Its saved layout must stay in sync with `Ginstall_cursor.S`, `ucontext_i.h`, and Linux signal-context offset definitions so capture and restore are compatible.

## Risks
- Context capture on IA-64 is architecture-dense and sensitive to RSE and NaT semantics; a subtle mistake produces corrupted unwind starting points that may only fail later.
- Because the routine is assembly-only, drift between saved offsets and the private context header is a significant maintenance risk.

## Test/Build Signals
- The build signal is successful assembly with the expected private context constants.
- A runtime signal is that a context captured here can seed `unw_init_local()` and produce a coherent first frame rather than a corrupted or partial state snapshot.
