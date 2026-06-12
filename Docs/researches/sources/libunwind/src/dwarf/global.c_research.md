# Research: sources/libunwind/src/dwarf/global.c

## Purpose
Initializes global memory pools used by the DWARF backend for register-state stack nodes and parsed CIE info.

## Important APIs/Data Structures
Defines `dwarf_reg_state_pool`, `dwarf_cie_info_pool`, and exports `dwarf_init()`.

## Control Flow
`dwarf_init()` simply calls `mempool_init()` for the two pool types and returns success.

## Dependencies
Depends on `dwarf_i.h` and the shared mempool implementation referenced there.

## Integration Points
Called during target-dependent initialization such as HPPA `tdep_init()`. The pools support `Gparser.c` caching/state-stack allocation and FDE/CIE metadata lifetime management.

## Risks
Global pools are shared mutable state, so thread-safe one-time initialization matters. If target init forgets to call `dwarf_init()`, later pool allocations fail unpredictably.

## Test/Build Signals
Build success is trivial. Runtime signals include successful DWARF unwinding with no pool-allocation crashes and proper reuse of allocated state nodes.
