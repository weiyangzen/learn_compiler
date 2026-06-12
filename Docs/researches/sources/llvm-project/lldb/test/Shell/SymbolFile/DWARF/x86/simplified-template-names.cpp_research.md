# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/simplified-template-names.cpp

## Purpose
This test verifies LLDB correctly computes fully qualified template names when debug info uses Clang's `-gsimple-template-names`, including type units.

## Important APIs/data structures
The source defines `outer_struct1::t1`, `outer_struct2::t1`, template `t2`, template `t3::t4`, and globals `v1`, `v2`, `v1_1`, `v1_2`, and `v3`.

## Control flow
One build enables `-gsimple-template-names` and checks DWARF completion logging for `v3`. A second build adds `-fdebug-types-section` and checks variable rendering plus type lookup for `t2<outer_struct1>` and `t2<outer_struct2>`.

## Dependencies
It requires `lld`, `%clangxx`, `ld.lld`, `%lldb`, and `FileCheck`.

## Integration points
It targets DWARF name completion, `DW_AT_signature`/type-unit following, template specialization reconstruction, and LLDB type lookup by template argument spelling.

## Risks
Simplified names can cause LLDB to confuse identical nested template basenames from different outer scopes or print incomplete template qualification.

## Test/build signals
Expected output includes log text `unique name: t3<t2<int> >::t4`, variables typed as `t2<outer_struct1::t1<int> >` and `t2<outer_struct2::t1<int> >`, and two distinct `type lookup` results.
