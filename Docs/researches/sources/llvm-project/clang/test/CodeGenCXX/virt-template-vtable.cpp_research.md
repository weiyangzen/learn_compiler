# Research: sources/llvm-project/clang/test/CodeGenCXX/virt-template-vtable.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/virt-template-vtable.cpp`
Purpose: verify vtable linkage for template classes with implicit/explicit instantiation and inheritance. `A<T>`, `B : A<int>`, `extern template class A<short>`, and `C/D` check `linkonce_odr` versus `weak_odr` vtables and that virtual methods are emitted where required. Integration role is template vtable ownership.
