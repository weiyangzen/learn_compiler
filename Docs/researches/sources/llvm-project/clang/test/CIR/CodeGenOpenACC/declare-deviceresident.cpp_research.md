# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/declare-deviceresident.cpp

Source group: `group-005082-4ddadef971d8`
Grouped report: `Docs/researches/groups/group-005082-4ddadef971d8_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/declare-deviceresident.cpp`
- Purpose: validates CIR lowering for `#pragma acc declare device_resident` on globals, namespace-scope variables, anonymous-namespace variables, static data members, parameters, locals, pointers, and array sections.
- Important symbols/configuration: `%clang_cc1 -fopenacc -emit-cir -fclangir`; key ops are `acc.declare_device_resident`, `acc.declare_enter`, `acc.declare_exit`, `acc.getdeviceptr`, `acc.delete`, `acc.global_ctor`, `acc.global_dtor`, and `acc.bounds` for `[1:1]` sections.
- Dependencies/integration: exercises CIR object lifetime and scope cleanup generation alongside OpenACC lowering; uses `FileCheck` regexes to tolerate mangled names for namespaces, anonymous namespaces, and static members.
- Risks/study notes: highly order-sensitive and scope-sensitive; the main regression targets are missing ctor/dtor wrappers for globals, incorrect array bound materialization, and misplaced cleanup scopes when multiple `declare` directives are nested inside member/free functions.
