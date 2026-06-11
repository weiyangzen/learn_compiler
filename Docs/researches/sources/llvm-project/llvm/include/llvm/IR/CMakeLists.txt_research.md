# Research: sources/llvm-project/llvm/include/llvm/IR/CMakeLists.txt

Source group: `group-006198-c29000c69479`
Grouped report: `Docs/researches/groups/group-006198-c29000c69479_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/CMakeLists.txt`
- Build script for generating IR-related headers via TableGen.
- Generates `Attributes.inc`, `RuntimeLibcalls.inc`, `IntrinsicImpl.inc`, `IntrinsicEnums.inc`, plus many target-specific intrinsic enum headers such as `IntrinsicsX86.h`, `IntrinsicsAArch64.h`, and `IntrinsicsRISCV.h`.
- Configuration is driven by repeatedly setting `LLVM_TARGET_DEFINITIONS` to `.td` files and invoking `tablegen(...)` with generator modes like `-gen-attrs`, `-gen-runtime-libcalls`, and `-gen-intrinsic-enums`.
- `add_public_tablegen_target(intrinsics_gen)` exposes a build target that other parts of LLVM can depend on.
- Integration role: this file is ABI/tooling-relevant because many IR enum/header artifacts consumed by the C++ headers are generated here, not handwritten.
- Risk/study note: intrinsic numbering and per-target enum surfaces are code-generated; consumers must treat generated headers as authoritative rather than hard-coding assumptions.
