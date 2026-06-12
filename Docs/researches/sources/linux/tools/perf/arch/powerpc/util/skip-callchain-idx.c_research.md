# Research: sources/linux/tools/perf/arch/powerpc/util/skip-callchain-idx.c

## Purpose
- Uses DWARF CFI to identify redundant PowerPC callchain entries caused by the kernel saving the link register conservatively.

## Important APIs/Data Structures
- `arch_skip_callchain_idx()` returns the callchain slot to ignore or `-1` when no slot should be skipped.
- `check_return_addr()` locates DWARF frame information for a mapped program counter.
- `check_return_reg()` inspects DWARF rules to decide whether the return address is on stack, in LR without a new frame, or in LR with an unused new frame.

## Control Flow
- The public hook validates the callchain, resolves the sampled IP to a map and DSO, maps the IP to DSO coordinates, and checks return-address location.
- If DWARF says the return address is on stack, slot 2 (LR) is skipped; if a new frame exists but LR is still live, slot 3 is skipped.
- CFI lookup tries `.eh_frame` first and falls back to `.debug_frame`.

## Dependencies
- Depends on elfutils libdwfl/libdw, perf thread/map/DSO/symbol helpers, and PowerPC callchain layout conventions.
- Requires DSOs to provide usable CFI for accurate decisions.

## Integration Points
- Called by generic callchain code through the architecture skip hook.
- Improves PowerPC call graphs by avoiding duplicate or undefined arcs.

## Risks
- Missing or inaccurate DWARF CFI causes the hook to return no skip, preserving duplicate callchain entries.
- Debug logging references `al.sym->name` without a local null check, so unusual symbol resolution failures could be fragile.
- The logic is tightly coupled to PowerPC kernel callchain slot ordering.

## Test/Build Signals
- Build signal is successful compilation with elfutils support.
- Runtime signal is cleaner PowerPC call graphs and debug traces showing skip decisions.
