# Research: sources/libunwind/src/ppc32/init.h

## Purpose
Provides the shared PPC32 cursor bootstrap routine used by local and remote initialization. It seeds DWARF register locations, reads initial IP/CFA, and clears per-cursor unwind bookkeeping.

## Important APIs/Data Structures
Important routine is `common_init_ppc32(struct cursor *c, unsigned use_prev_instr)`. It populates `c->dwarf.loc[]`, updates `dwarf.ip` and `dwarf.cfa`, and resets signal/proc-info state fields such as `pi_valid`, `hint`, and `prev_rs`.

## Control Flow
Initializes GPR locations, then FPR locations, then control-register locations like `CTR`, `XER`, `CCR`, `LR`, and `FPSCR`. It reads the starting IP from `LR`, the CFA from `R1`, resets signal-frame state, and returns an error if either DWARF read fails.

## Dependencies
Depends on `unwind_i.h` plus DWARF location helpers such as `DWARF_REG_LOC`, `DWARF_FPREG_LOC`, and `dwarf_get()`.

## Integration Points
Acts as the bridge between architecture-neutral cursor setup and PPC32 register numbering. Any init path that wants a usable PPC32 cursor flows through this helper.

## Risks
Key risk is hard-coded context assumptions: initial IP from `LR` and CFA from `R1` may be wrong for malformed or unusual contexts. New preserved registers would also require explicit additions here.

## Test/Build Signals
Header is meant to be included into real init translation units. Practical validation is successful PPC32 cursor init with correct initial IP/CFA and clean proc-info state.
