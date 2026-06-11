# Research: sources/llvm-project/clang/test/Driver/ve-toolchain.cpp

Source group: `group-005820-c027e19d7699`
Grouped report: `Docs/researches/groups/group-005820-c027e19d7699_research.md`

## `sources/llvm-project/clang/test/Driver/ve-toolchain.cpp`
C++ variant of the VE toolchain test, adding libc++ include search, `NCC_CPLUS_INCLUDE_PATH`, and C++ runtime link libraries (`-lc++ -lc++abi -lunwind -lpthread -ldl`). Integration role is validating that VE’s C++ include/link policy layers cleanly over the C toolchain behavior.
