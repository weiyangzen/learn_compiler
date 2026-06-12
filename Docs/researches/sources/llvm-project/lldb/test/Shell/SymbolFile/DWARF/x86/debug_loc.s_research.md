# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/debug_loc.s

## Purpose
This test exercises LLDB's handling of legacy `.debug_loc` and DWARF v5 `.debug_loclists`, including malformed or empty location data. It validates both active-address lookup and full variable range display.

## Important APIs/Data Structures
The assembly uses macros to emit either `.debug_loc` offset pairs or `.debug_loclists` entries depending on `LOC`/`LOCLISTS`. Variables `x0` through `x4` reference lists with register expressions, empty lists, base-address entries, and intentionally invalid start-index data.

## Control Flow
The test assembles once with `--defsym LOC=0` and once with `--defsym LOCLISTS=0`. LLDB performs `image lookup -v -a 0`, `image lookup -v -a 2`, `image dump symfile`, and `-show-variable-ranges` lookups, checking selected and full ranges.

## Dependencies
Depends on `llvm-mc`, LLDB, FileCheck, x86 register names, and SymbolFileDWARF support for both location-list encodings.

## Integration Points
This integrates variable DIE parsing, location-list decoding, address-sensitive variable display, and symbol-file dump formatting.

## Risks
Risks include crashes on invalid loclists, incorrect range filtering by lookup address, and divergence between concise lookup output and full `-show-variable-ranges` output.

## Test and Build Signals
Passing signals include `x0` switching from `DW_OP_reg5 RDI` to `DW_OP_reg0 RAX`, `x1` showing `<empty>`, `x3` appearing at address 2, and loclists-specific handling of `x4`.
