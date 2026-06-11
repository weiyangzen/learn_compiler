# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-typedef.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-typedef.cpp`
Covers instantiation-time failures for dependent typedefs that form invalid types. `add_pointer<T>::type` is valid for object types, rejects references (`T = int&`), and later drives return-type conversion diagnostics in `test2` / `test3`; dependency is plain template semantic checking under `-verify`. Study note: this separates “typedef itself is ill-formed on substitution” from later use-site conversion failures, so it is a targeted regression for when Clang emits each error.
