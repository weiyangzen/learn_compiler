# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_cls.c

Source group: `group-005124-dd109676dcb9`
Grouped report: `Docs/researches/groups/group-005124-dd109676dcb9_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_cls.c`
- Purpose: tests signed-count-leading-sign-bits intrinsic `svcls` for signed inputs returning unsigned counts under `_z/_m/_x`.
- Important symbols/config: unlike some other files, RUN lines omit `-fclang-abi-compat=latest`; return types are unsigned vectors even for signed inputs. `_z` passes `zeroinitializer`, `_m` passes `inactive`, `_x` passes `undef`.
- Dependencies: `<arm_sve.h>`, `llvm.aarch64.sve.cls.*`, `convert.from.svbool`.
- Integration role: validates the inactive-lane policy encoding in the first intrinsic operand and correct signed-source/unsigned-result typing at the ACLE layer.
- Risks: `_x` semantics rely on `undef`, which is historically sensitive to LLVM IR evolution; signed-input/unsigned-output API mapping is easy to misunderstand when maintaining tests.
- Study notes: this file is a clean template for first-operand-controlled SVE unary ops where masking behavior is expressed by the inactive-value operand rather than a pre-`select`.
