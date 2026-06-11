# Research: sources/llvm-project/clang/test/CodeGenCXX/visibility.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/visibility.cpp`
Purpose: the large umbrella test for Clang C++ visibility propagation across namespaces, classes, nested classes, templates, non-type template arguments, explicit instantiations/specializations, RTTI/vtables/VTTs, static locals, inline members, anonymous namespaces, and pragma-applied visibility. It covers many edge cases (`Test1`-`test75`, `PR*`, `pragma_test`) and repeatedly contrasts default versus `-fvisibility=hidden`. This is the primary study file for Clang’s visibility lattice; the biggest risk is precedence mistakes between explicit attributes, template argument visibility/linkage, namespace pragmas, and TU defaults.
