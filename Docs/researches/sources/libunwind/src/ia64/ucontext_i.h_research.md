# Research: sources/libunwind/src/ia64/ucontext_i.h

## Purpose
- This private header defines IA-64 context-layout constants shared between context capture and context restore assembly paths.
- It exists specifically for internal libunwind use and is not intended to be installed as a public header.

## Important APIs/Data Structures
- The header exports signal-mask constants, private signal-context offsets such as `SC_FLAGS`, `SC_NAT`, `SC_BSP`, `SC_RNAT`, `SC_UNAT`, `SC_FPSR`, `SC_PFS`, `SC_LC`, `SC_PR`, `SC_BR`, `SC_GR`, `SC_FR`, and `SC_MASK`, plus the `IA64_SC_FLAG_SYNCHRONOUS_BIT` constant.
- It also defines symbolic scratch-register aliases like `rTMP`, `rPOS`, `rNAT`, `rBSP`, `rRNAT`, `rUNAT`, `rFPSR`, `rPFS`, `rLC`, and `rPR` that assembly files use when building or restoring contexts.

## Control Flow
- There is no runtime logic in the header; it is a shared constant map for assembly code.
- Its definitions ensure the capture and restore sides talk about the same saved-context layout without duplicating raw numeric offsets in multiple files.

## Dependencies
- The header depends on the private IA-64 context layout used by libunwind's capture and restore assembly, which intentionally parallels but does not publicly expose libc internals.
- Assembly sources such as `getcontext.S` and `Ginstall_cursor.S` assume these constants are exact and complete.

## Integration Points
- The header is included by IA-64 assembly files that need to read or write saved contexts or signal masks.
- It forms part of the private ABI connecting local context capture, signal-frame resume, and any assembly-level manipulation of saved register state.

## Risks
- Because the constants are shared across multiple assembly files, any incorrect update can break both capture and restore in different ways.
- The header is private and layout-driven, so stale values may not be caught until runtime because there is no type-checked structure definition enforcing them.

## Test/Build Signals
- The build signal is successful assembly inclusion wherever the private context layout is needed.
- A runtime signal is round-trip consistency between captured contexts and later restore or unwind operations that interpret the same fields.
