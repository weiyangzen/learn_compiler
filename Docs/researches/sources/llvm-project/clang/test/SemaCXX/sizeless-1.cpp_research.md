# Research: sources/llvm-project/clang/test/SemaCXX/sizeless-1.cpp

Source group: `group-006076-001b9188e3a2`
Grouped report: `Docs/researches/groups/group-006076-001b9188e3a2_research.md`

## `sources/llvm-project/clang/test/SemaCXX/sizeless-1.cpp`
Extensive AArch64 SVE sizeless-type semantic test covering storage duration, `sizeof`/`alignof`, initialization, assignment, casts, pointer arithmetic, overload resolution, exceptions, templates, lambdas, range-for, type traits, and more across C++98–17. Key types are `svint8_t`, `svint16_t`, plus template helpers like `s_template`, `wrapper<T>`, and `constructible_from_sizeless`. Integration role is the core semantic contract for sizeless SVE vector types, which is ABI/toolchain-relevant; risk is enormous surface area, but the file is well-partitioned by operation class.
