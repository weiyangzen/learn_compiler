# Research: sources/llvm-project/clang/test/CodeGenCUDA/cxx-call-kernel.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGenCUDA/cxx-call-kernel.cpp`
HIP/CUDA interop regression ensuring a C++ kernel symbol can be passed to `hipLaunchKernel` and registered correctly when linked as bitcode. Key dependency is the local `cuda.h`; integration role is kernel stub symbol/address formation across separate compilation.
