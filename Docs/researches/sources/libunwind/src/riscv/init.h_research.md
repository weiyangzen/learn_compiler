# Research: sources/libunwind/src/riscv/init.h

## Purpose
Provides the shared RISC-V cursor bootstrap routine for both local and remote initialization. It seeds the DWARF location array, reads initial IP/CFA, and clears signal/proc-info bookkeeping.

## Important APIs/Data Structures
Important routine is `common_init(struct cursor *c, unsigned use_prev_instr)`. Important state includes integer-register locations, the separate PC location, and signal-frame fields `sigcontext_format`, `sigcontext_addr`, `sigcontext_sp`, and `sigcontext_pc`.

## Control Flow
Fills DWARF locations for the 32 integer registers, nulls the remaining preserved-register slots, sets the PC location explicitly, reads IP and CFA through `dwarf_get()`, clears signal-frame metadata, and resets generic DWARF cursor bookkeeping.

## Dependencies
Depends on `unwind_i.h` and the common DWARF location/get helpers.

## Integration Points
Shared foundation for `unw_init_local()`, `unw_init_local2()`, and `unw_init_remote()` on RISC-V.

## Risks
Notable design risk is the convention that PC is modeled separately and later aliased through location slot 0 by accessors, so related code must stay in sync.

## Test/Build Signals
Runtime signal is a freshly initialized RISC-V cursor with correct IP, CFA, and clean signal/proc-info state.
