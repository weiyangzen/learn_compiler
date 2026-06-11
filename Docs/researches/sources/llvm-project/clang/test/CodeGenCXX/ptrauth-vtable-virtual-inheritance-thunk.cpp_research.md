# Research: sources/llvm-project/clang/test/CodeGenCXX/ptrauth-vtable-virtual-inheritance-thunk.cpp

Source group: `group-005794-ac6c95118eb8`
Grouped report: `Docs/researches/groups/group-005794-ac6c95118eb8_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ptrauth-vtable-virtual-inheritance-thunk.cpp`
Exercises C++ CodeGen for pointer-authenticated vtables, VTTs, construction vtables, RTTI, and virtual-inheritance thunks on `arm64-apple-ios` and `aarch64-linux-gnu` with `-fptrauth-intrinsics`, `-fptrauth-calls`, and vtable pointer type discrimination. Important symbols are the signed `_ZTV*`, `_ZTT*`, `_ZTC*`, RTTI globals, and thunk entrypoints like `_ZTv0_n48_*`; the file’s role is ABI regression coverage for ptrauth discriminator selection and thunk authentication, with risk concentrated in target-specific offsets, Darwin/ELF linkage differences, and destructor thunk variants carrying different authenticated constants.
