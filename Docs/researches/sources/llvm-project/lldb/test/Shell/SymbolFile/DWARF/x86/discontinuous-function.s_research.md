# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/discontinuous-function.s

## Purpose
This test verifies LLDB's handling of a function whose code is split across discontiguous address ranges. It checks lookup, regex lookup, expression address-of, and breakpoint prologue behavior.

## Important APIs/Data Structures
The file uses `split-file` to create an assembly input and LLDB command script. DWARF sections include `.debug_info`, `.debug_abbrev`, `.debug_rnglists`, and `.debug_line`; symbols include `foo` and several `foo.__part.*` fragments.

## Control Flow
The generated assembly is assembled with `llvm-mc`. LLDB runs scripted commands: `image lookup -v -n foo`, regex lookup for `^foo$`, `expr -- &foo`, and breakpoints on `foo` with `--skip-prologue` false and true. Each command must account for the discontiguous range list.

## Dependencies
Depends on `split-file`, `llvm-mc`, LLDB, FileCheck, and DWARF v5 range-list support.

## Integration Points
This integrates SymbolFileDWARF range-list decoding with function lookup, expression symbol address resolution, line-table prologue analysis, and breakpoint placement.

## Risks
Risks include collapsing ranges into a single span, selecting a fragment symbol instead of canonical `foo`, or placing prologue-skipping breakpoints outside the first real range.

## Test and Build Signals
Passing output shows `foo` ranges `[0x0-0xf)[0x15-0x1d)`, `&foo = 0x7`, and breakpoints at `0x7` and `0x8`.
