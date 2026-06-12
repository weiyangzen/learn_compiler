# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/dwarf5-lazy-dwo.c

## Purpose

This Linux shell test verifies lazy loading of DWARF v5 split-DWARF `.dwo` files. It builds two compile units from the same source and checks that LLDB loads the DWO for the CU containing `main` but does not eagerly load the unrelated second DWO.

## Important APIs/Data Structures

The source uses preprocessor variants: `ONE` defines `int main()`, while the other branch defines global `int x`. The important APIs are the lit build commands using `-gdwarf-5 -gpubnames -gsplit-dwarf`, LLDB object logging, `b main`, `run`, and `image lookup -n main -v`. The data structures under test are DWARF v5 skeleton CUs, pubnames/index data, and DWO-backed compile units.

## Control Flow

The test compiles two object files with split DWARF, links them, enables LLDB object logging, sets a breakpoint on `main`, runs, and performs verbose image lookup. `CHECK-NOT` assertions around each stage ensure `2.dwo` is absent while `1.dwo` appears only when the `main` CU is needed.

## Dependencies

It depends on Linux split-DWARF support in Clang, LLDB's DWARF v5 reader, object logging, and FileCheck ordering. The test is Linux-only because the command comments state `-gsplit-dwarf` support is limited there for this scenario.

## Integration Points

This integrates with `SymbolFileDWARF` DWO discovery, CU indexing, and lazy type/compile-unit materialization. It also protects debugger startup and breakpoint-setting performance by avoiding unnecessary DWO loads.

## Risks

The main risk is accidental eager loading when building indexes or resolving breakpoints, which would regress performance and violate the `CHECK-NOT: 2.dwo` constraints. Another risk is log-format drift: the test depends on DWO names appearing in object logs.

## Test and Build Signals

Passing signals are the breakpoint stop, an `image lookup` result for the C99 compile unit, log output mentioning `1.dwo`, and no log output mentioning `2.dwo`. Build signals include successful DWARF v5 split-DWARF compilation and link on Linux.
