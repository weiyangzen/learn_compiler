# Research: sources/llvm-project/lld/test/COFF/Inputs/loadconfig-cfg-x64.s

## Purpose
Minimal x64 `_load_config_used` fixture for Control Flow Guard tests. It defines the load config fields needed for guard function IDs and flags.

## Important APIs/Data Structures
Uses `.00cfg`, global `_load_config_used`, size value `256`, padding, `.quad __guard_fids_table`, `.quad __guard_fids_count`, and `.long __guard_flags`.

## Control Flow
When linked with `/guard:cf`, lld fills or resolves the guard table symbols and emits a load config directory pointing at the guard function ID table and count.

## Dependencies
Depends on PE/COFF load config layout for x64, guard-cf synthetic symbols, and assembly support for quad relocations.

## Integration Points
Paired with guarded function objects in CFG tests to validate the load config data directory and guard flags.

## Risks
Padding values encode field offsets. A size or fill change may move guard fields and make the generated PE invalid for the intended test.

## Test/Build Signals
Expected checks inspect the load config directory for guard table/count/flags and verify no unresolved `__guard_*` references remain.

