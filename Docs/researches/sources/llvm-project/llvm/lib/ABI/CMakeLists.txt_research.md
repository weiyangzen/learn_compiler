# Research: sources/llvm-project/llvm/lib/ABI/CMakeLists.txt

Source group: `group-006249-48c7769b0371`
Grouped report: `Docs/researches/groups/group-006249-48c7769b0371_research.md`

## `sources/llvm-project/llvm/lib/ABI/CMakeLists.txt`
This CMake file defines the `LLVMABI` component library and its compilation unit list. It exposes headers under `llvm/ABI`, depends on generated intrinsics (`intrinsics_gen`), and links against `Core` and `Support`. Integration role is build-system composition for LLVM’s ABI abstraction layer, including target-specific code in `Targets/BPF.cpp`. Study note: file membership here is the authoritative visible subset boundary for this library in the prompt.
