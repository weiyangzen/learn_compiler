# Research: sources/libunwind/src/ppc64/init.h

## Purpose
Provides the shared PPC64 cursor bootstrap routine. It seeds DWARF locations for the PPC64 register set, reads initial IP/CFA, and clears signal/proc-info bookkeeping before stepping begins.

## Important APIs/Data Structures
Important routine is `common_init_ppc64(struct cursor *c, unsigned use_prev_instr)`. It initializes location entries for GPRs, FPRs, vector registers, CR fields, and special registers like `CTR`, `VSCR`, `XER`, `LR`, `VRSAVE`, and `NIP`.

## Control Flow
It fills the location arrays by register class, reads the initial IP from `NIP`, reads the CFA from `R1`, clears signal-frame metadata, and resets generic DWARF cursor bookkeeping such as `args_size`, `pi_valid`, and `prev_rs`.

## Dependencies
Depends on `unwind_i.h` and the common DWARF location/get helpers.

## Integration Points
Shared foundation for local and remote PPC64 cursor initialization. Any usable PPC64 cursor starts from this state model.

## Risks
Risks are completeness and hard-coded assumptions about the initial context. New preserved registers would need explicit additions here.

## Test/Build Signals
Build signal is inclusion into real init translation units; runtime signal is a freshly initialized PPC64 cursor with correct IP, CFA, and clean caches.
