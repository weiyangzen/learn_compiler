# Research: sources/llvm-project/compiler-rt/include/sanitizer/scudo_interface.h

## Purpose

`scudo_interface.h` exposes the public Scudo allocator runtime hooks for default options, runtime RSS limits, and allocator statistics.

## Important APIs/Data Structures

The header declares `__scudo_default_options()`, `__scudo_set_rss_limit(size_t LimitMb, int HardLimit)`, and `__scudo_print_stats()`. There are no public Scudo data structures in this file.

## Control Flow

Applications can provide `__scudo_default_options()` to seed runtime flags. At runtime, trusted code can call `__scudo_set_rss_limit()` to set or clear soft or hard RSS limits, and `__scudo_print_stats()` to emit primary and secondary allocator statistics.

## Dependencies

The file depends on `sanitizer/common_interface_defs.h` for portable sanitizer declarations and C calling convention macros.

## Integration Points

The Scudo runtime resolves these symbols as its public control ABI. Operational tooling can call the stats and RSS-limit functions without depending on allocator internals.

## Risks

The RSS-limit API explicitly requires trusted parameters; exposing it to untrusted callers could create denial-of-service or policy bypass behavior. Statistics are printed text and should not be treated as a stable parsing contract.

## Test/Build Signals

Build signals are C/C++ inclusion and successful linkage with Scudo. Runtime signals include default options taking effect, RSS limits changing allocator behavior, removing a limit with `LimitMb == 0`, and stats output covering both primary and secondary allocators.
