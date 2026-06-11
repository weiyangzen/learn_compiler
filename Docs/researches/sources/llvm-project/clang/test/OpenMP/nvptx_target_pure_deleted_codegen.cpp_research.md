# Research: sources/llvm-project/clang/test/OpenMP/nvptx_target_pure_deleted_codegen.cpp

Source group: `group-005885-98d95aec1b75`
Grouped report: `Docs/researches/groups/group-005885-98d95aec1b75_research.md`

## `sources/llvm-project/clang/test/OpenMP/nvptx_target_pure_deleted_codegen.cpp`
- Purpose: device-side C++ ABI/codegen test for an abstract base class with a pure virtual function and a derived class containing a deleted member, inside an OpenMP `target` region.
- Important symbols/config: `Base::foo() = 0`, `Derived::foo() override`, `Derived::bar() = delete`, and `target()` creating `Derived` and calling `foo()`. RUN lines cover 64-bit and 32-bit NVPTX offload, protected visibility, optional exceptions, and `-fno-rtti`.
- Dependencies: OpenMP target codegen plus C++ vtable emission on the NVPTX device target. The checks only look for emitted vtables and the absence of RTTI/typeinfo artifacts.
- Integration role: confirms that offloaded device compilation emits the minimal ABI data needed for virtual dispatch in a target region, without pulling in `class_type_info` when RTTI is disabled and without treating a deleted non-virtual member as something that needs extra runtime metadata.
- Risks: narrow behavioral scope. It does not test calling the deleted function or broader inheritance behavior; it mainly guards against accidental RTTI/typeinfo emission and vtable shape regressions.
- Study notes: the expected `Derived` vtable contains only the concrete `foo` entry, while `Base` is emitted as a zeroed abstract vtable placeholder. This is a compact ABI sanity test more than a semantic OpenMP test.
