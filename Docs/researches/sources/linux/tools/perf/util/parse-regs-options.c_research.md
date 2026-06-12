# Research: sources/linux/tools/perf/util/parse-regs-options.c

## Purpose
`parse-regs-options.c` parses user-requested register sampling lists for perf record options. It maps textual register names to architecture-specific perf register masks.

## Important APIs/data structures
Public parse-options callbacks are `parse_user_regs` and `parse_intr_regs`. Internal `list_perf_regs` prints available registers for `?`, and `name_to_perf_reg_mask` maps a single case-insensitive register name to a bit in either the user or interrupt register mask.

## Control flow
Both public callbacks call `__parse_regs` with an `intr` flag. The parser rejects duplicate option use when the output mask is already nonzero, selects the valid architecture mask through `perf_user_reg_mask` or `perf_intr_reg_mask`, defaults to the full mask when no argument is supplied, splits comma-separated names, handles `?` by listing available registers, and ORs each recognized register bit into the output mask.

## Dependencies
It depends on `dwarf-regs.h`, perf register abstraction APIs, parse-options callback conventions, debug/UI warning helpers, and host ELF constants (`EM_HOST`, `EF_HOST`).

## Integration points
Perf record option parsing uses these callbacks for user and interrupt register sample options. The actual name/mask mapping is architecture-specific and provided by `perf_regs` implementations.

## Risks
Unknown names fail the whole parse after possibly mutating the output mask. Register aliases can map to duplicate names; `list_perf_regs` suppresses consecutive duplicate names only. The parser assumes at most 64 register bits.

## Test/build signals
Tests should cover default full-mask behavior, comma lists, unknown names, `?` listing, duplicate option rejection, and every supported architecture's register name table.
