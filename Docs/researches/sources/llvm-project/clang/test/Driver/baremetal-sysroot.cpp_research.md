# Research: sources/llvm-project/clang/test/Driver/baremetal-sysroot.cpp

Source group: `group-005806-0820ce15b869`
Grouped report: `Docs/researches/groups/group-005806-0820ce15b869_research.md`

## `sources/llvm-project/clang/test/Driver/baremetal-sysroot.cpp`
- Purpose: verifies default sysroot discovery relative to the installed clang binary.
- Key coverage: a symlinked `clang` under `baremetal_default_sysroot/bin` must find `lib/clang-runtimes/armv6m-none-eabi` includes and libs when `--sysroot=` is empty.
- Dependencies/integration: filesystem setup with `mkdir`/`ln -s`, then `%clang -###`.
- Risks/study notes: path/symlink resolution is the key contract; only the C++ default runtime path is checked.
