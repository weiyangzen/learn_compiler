# Research: sources/llvm-project/clang/test/CXX/temp/temp.spec/temp.explicit/p1-emit.cpp

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/temp.explicit/p1-emit.cpp`
LLVM emission test for explicit instantiation of static data members. `template int X<int>::member1/member2;` must produce `weak_odr` globals, while ordinary implicit instantiation in `get` uses `linkonce_odr`/`external` according to whether an initializer exists.
