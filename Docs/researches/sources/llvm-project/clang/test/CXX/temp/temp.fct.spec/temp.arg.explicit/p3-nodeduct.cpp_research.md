# Research: sources/llvm-project/clang/test/CXX/temp/temp.fct.spec/temp.arg.explicit/p3-nodeduct.cpp

Source group: `group-005099-ac3769052d48`
Grouped report: `Docs/researches/groups/group-005099-ac3769052d48_research.md`

## `sources/llvm-project/clang/test/CXX/temp/temp.fct.spec/temp.arg.explicit/p3-nodeduct.cpp`
Purpose: checks template-ids naming functions in non-deduced contexts such as passing function pointers, NTTPs, and `__typeof__`. `Call(f<int>)`, `Constant<void(int), &f<int>>`, and `__typeof__(f<int>)` are positive; the overloaded `g<float>` case intentionally fails because the template-id does not resolve to a unique function.
