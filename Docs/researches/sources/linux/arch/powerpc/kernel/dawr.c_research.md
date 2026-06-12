# Research: sources/linux/arch/powerpc/kernel/dawr.c

## Purpose
Provides Data Address Watchpoint Register programming helpers and an admin override path for enabling DAWR on systems where hypervisor policy may block it.

## Important APIs/data structures
- Exported global `dawr_force_enable`.
- `set_dawr(int nr, struct arch_hw_breakpoint *brk)`: computes DAWR/DAWRX encoding from breakpoint attributes and writes either via platform callback or direct SPR access.
- `disable_dawrs_cb()`: clears all watchpoint slots on all CPUs.
- `dawr_write_file_bool()`: debugfs write wrapper that validates hypervisor permission and propagates DAWR clearing.
- `dawr_force_setup()`: `arch_initcall` that decides whether to expose the debugfs control.

## Control flow
- `set_dawr()` encodes address, access type, translation mode, privilege mask, and length into DAWRX fields.
- If `ppc_md.set_dawr` exists, the platform callback owns the final write; otherwise direct SPR writes are used for slot 0 or 1.
- Boot-time setup permanently enables DAWR on CPUs that already advertise `CPU_FTR_DAWR`; for POWER9 without that flag, it creates `dawr_enable_dangerous` in debugfs.
- Clearing the debugfs toggle fans out to all CPUs with `smp_call_function()`.

## Dependencies
- Depends on breakpoint structures, platform machine descriptor `ppc_md`, firmware feature detection, debugfs helpers, and direct SPR accessors.

## Integration points
- Used by hardware breakpoint/watchpoint code through `set_dawr()`.
- Integrates with platform firmware policy and the architecture debugfs directory.

## Risks
- The file deliberately exposes a dangerous admin override on POWER9; misuse can enable unsupported DAWR access under a restrictive hypervisor.
- DAWR length encoding is nontrivial; off-by-one or alignment errors would program the wrong watch range.

## Test/build signals
- Build signal is successful linkage with breakpoint and debugfs support.
- Runtime signals include successful watchpoint programming, expected hypervisor refusal when disabled, and proper cleanup of DAWR state across CPUs.
