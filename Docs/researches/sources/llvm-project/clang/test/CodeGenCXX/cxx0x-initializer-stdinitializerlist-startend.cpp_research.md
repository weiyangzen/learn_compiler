# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx0x-initializer-stdinitializerlist-startend.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx0x-initializer-stdinitializerlist-startend.cpp`
Uses a libc++-style `initializer_list` implemented with `begin/end` pointers to test global and local list construction and destruction ordering around other locals. Important symbols are `globalInitList1`, `fn1`, `fn2`, `fn3`, `destroyme1`, and `destroyme2`; the risk is miscomputing end pointers or destroying backing-array elements at the wrong scope.
