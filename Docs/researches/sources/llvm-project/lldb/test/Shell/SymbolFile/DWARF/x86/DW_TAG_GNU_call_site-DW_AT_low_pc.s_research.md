# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/DW_TAG_GNU_call_site-DW_AT_low_pc.s

## Purpose
This Linux x86_64 test verifies LLDB supports GNU DWARF-4 call-site entry values when `DW_TAG_GNU_call_site` attributes appear in GCC order with `DW_AT_low_pc` before `DW_AT_abstract_origin`.

## Important APIs/Data Structures
The assembly models functions `main`, `a`, and `b`, GNU call-site DIEs, `DW_TAG_GNU_call_site_parameter`, `DW_AT_GNU_call_site_value`, and an expression scenario where parameter `p` should be recoverable at a breakpoint.

## Control Flow
The test builds with `%clang_host`, runs LLDB, executes the program, evaluates `p`, and checks that it is `1`.

## Dependencies
It requires target x86_64, Linux, `lld`, host Clang, LLDB expression evaluation, and FileCheck.

## Integration Points
The file tests LLDB's GNU entry-value support, call-site DIE parsing independent of attribute order, and expression lookup for optimized-away parameters.

## Risks
Attribute-order assumptions can make GCC-produced DWARF fail while Clang-produced DWARF works. Entry values are also tightly tied to call-site PC matching.

## Test and Build Signals
Success is `(int) $0 = 1` for expression `p`.
